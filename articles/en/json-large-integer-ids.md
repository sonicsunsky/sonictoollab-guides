---
title: "Why JSON.parse Changes Large Integer IDs in JavaScript"
canonical_url: "https://sonictoollab.com/articles/json-large-integer-ids"
date_published: "2026-12-07"
date_modified: "2026-12-07"
category: "productivity"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/json-formatter"
---

# Why JSON.parse Changes Large Integer IDs in JavaScript

If an order ID ends in `993` in the network response and `992` in JavaScript, save the raw response before opening it in a formatter. A console view of an already parsed object can conceal where the digits changed.

## Reproduce the collision with two adjacent IDs

Run the following in Node or a browser console. Keep the JSON inside a string to ensure the JavaScript parser does not round a numeric literal before the test even begins.

```
const raw = '[{"id":9007199254740992},{"id":9007199254740993}]'
const rows = JSON.parse(raw)
console.log(rows.map(row => row.id)) // [9007199254740992, 9007199254740992]
console.log(new Map(rows.map(row => [row.id, row])).size) // 1
```

The two orders now have the same Map key, so the second entry overwrites the first. Some larger integers are exactly representable, but beyond the safe range you cannot rely on adjacent integers remaining distinct. Comparing the raw response, the parsed values, and the resulting Map size isolates each step.

## Find the first boundary that changes the digits

Start with two synthetic orders and a refund that points to one of them. Record the identifier and its type at the database query, the driver result, the HTTP response body, and the client object. Investigate the first checkpoint that disagrees with the previous one. A shared fixture lets the teams responsible for each layer compare the same data.

1.  **Database and driver.** Read the test rows in the database client and compare those digits with the type and value returned to the application. A string and a number may look the same in a log. Record `typeof` in JavaScript or use an assertion against the actual field type. If precision is already gone, changing the frontend parser will leave you with exactly the same wrong data.
2.  **API and wire representation.** Inspect the raw response in the network panel. The Preview tab can show already parsed values. If the driver result is correct but the response contains a rounded number, inspect schema coercion, DTO mapping, and response serialization. Save this response as an integration fixture so frontend and backend tests use the same bytes.
3.  **Browser and downstream storage.** If the response contains the original digits, check the parsed object before checking the rendered table. A table can show both records while a parallel Map overwrites one of them. Check exported rows and the keys used by caches or selection controls too. Two orders displayed correctly can still open the same detail page when the UI uses a rounded lookup key.

Extend the test with `9223372036854775806` and `9223372036854775807`, the last two values in the signed 64-bit integer range. Both are valid integers and collapse to the same JavaScript Number. Include `"000042"` if the contract allows identifiers with leading zeroes. A BigInt preserves the numeric value but loses that spelling. Decide whether you are protecting an identifier or a quantity before choosing a representation.

## Choose a fix at the boundary you control

1.  **You control the API.** Serialize opaque IDs as decimal strings, for example `{"id":"9007199254740993"}`. Inspect the database driver's return type as well. Converting an already rounded Number to a string only preserves the rounded value.
2.  **You have the original JSON and the runtime provides reviver context.source.** Read the source token for the known ID field and retain it as a string, or convert it to BigInt if you need arithmetic. Feature-detect the context and validate the token. The example below throws when the source is unavailable so the caller can fall back to a lossless parser.
3.  **You support older runtimes.** Read the body with `response.text()` and use a JSON parser that preserves numeric tokens before conversion. Choose strings, BigInt, or another exact type according to the field contract. Validate with escaped quotes, nested objects, arrays, and exponent notation. Regex replacements can accidentally modify numbers inside quoted text.

### Database drivers and API services

**PostgreSQL with pg.** The default parser in node-postgres leaves `int8` results as strings. Look for a global parser override if the app receives a Number. An override written to simplify `COUNT(*)` can also change unrelated `int8` columns, including identifiers. Handle counts where their actual range is known, and leave identifiers in their exact representation. A targeted query can project `id::text AS id` when you need a clear text contract across database drivers. Still inspect the ORM mapping and the returned API type.

**MySQL with mysql2.** Enabling the documented `supportBigNumbers` and `bigNumberStrings` settings together makes `BIGINT` and `DECIMAL` column values arrive as strings. That change also affects unrelated decimal values, so check serializers and calculations before enabling it on a shared connection. If you only need to preserve one identifier, `CAST(id AS CHAR) AS id` can make the change local to that query. Exercise both sides of the safe integer boundary to check that the API now returns a consistent type.

**Go or Java behind the API.** Go decodes JSON numbers into `float64` when the destination is an untyped `any`. If your service must inspect an incoming bare number, use `Decoder.UseNumber()` to hold it as `json.Number` and read the exact token via its `String()` method. Remapping to a string field before serving the browser is still necessary when the wire contract expects strings. In Java, Jackson's `USE_BIG_INTEGER_FOR_INTS` can preserve integers in untyped deserialization. The response contract still determines whether JavaScript receives a JSON string or a bare number. In a typed service, prefer an explicit field contract and assert the transmitted representation in an API test.

## Recover an ID from the source token

```
const preciseRows = JSON.parse(raw, (key, value, context) => {
  if (key !== 'id') return value
  if (typeof value === 'string' && /^[0-9]+$/.test(value)) return value
  if (typeof value !== 'number' || !context?.source || !/^[0-9]+$/.test(context.source)) {
    throw new TypeError('Expected an integer ID with its original source')
  }
  return context.source
})
console.log(preciseRows.map(row => row.id)) // ['9007199254740992', '9007199254740993']
console.log(new Map(preciseRows.map(row => [row.id, row])).size) // 2
```

The sample treats every field named `id` as a non-negative integer identifier. Narrow that rule to the appropriate object if the API uses the same field name for multiple purposes. For arithmetic, construct a BigInt from a validated string. Convert it explicitly to the wire representation when writing JSON. Native `JSON.stringify` rejects BigInt by default.

## Serialize the ID and verify the full round trip

Use BigInt inside the service when a calculation requires it, then build a response DTO that converts the specified identifier to a string. A global `BigInt.prototype.toJSON` change affects unrelated endpoints and third-party code. A conversion inside the order endpoint lets you migrate one contract at a time. If you temporarily accept both strings and legacy numbers, convert the number only when `Number.isSafeInteger` returns true. Surface an explicit error for an unsafe number rather than storing the digits it happens to display.

```
const first = '9223372036854775806'
const second = '9223372036854775807'
console.log(Number(first) === Number(second)) // true

const internalOrder = { id: BigInt(second) }
try {
  JSON.stringify(internalOrder)
} catch (error) {
  console.log(error.name) // TypeError
}
const response = JSON.stringify({ id: internalOrder.id.toString() })
console.log(response) // {"id":"9223372036854775807"}
console.log(JSON.parse(response).id === second) // true
```

Run one complete read-and-write round trip using the synthetic pair. Read the response as text, confirm that both IDs are quoted, and use each returned ID in a separate follow-up lookup. Verify that the server returns the intended row for each lookup and that a browser list still holds both selections. If the client uses a schema library, cover its input coercion with a separate test. That catches a string-to-number conversion introduced after the server bug was fixed.

Apply the same checks to queues and exports when they carry the identifier forward. In a message consumer, test the value after deserialization and before any map key or database insert. In a spreadsheet export, inspect the actual file and the imported value. A CSV text file can contain exact digits but a spreadsheet app may infer a numeric column when it opens the file. A successful API test should not be the only test for those later boundaries.

Paste the bare-number sample into the [JSON Formatter](https://sonictoollab.com/tools/json-formatter), compare the final digits, then repeat with both IDs quoted. The formatter uses native `JSON.parse()` and is suitable for indenting ordinary JSON. Keep the original response as your reference when diagnosing precision loss in a production export.

A regression fixture should include the largest safe integer, two neighboring large IDs, the same IDs as quoted strings, and a string identifier with leading zeroes. Assert the exact value and type at the consumer boundary. Include an assertion that the downstream collection still contains both records.

## Runtime support and how to detect it

These are the first versions listed for the reviver context in MDN Browser Compatibility Data. A container, embedded WebView, or managed browser can run a different engine from your development machine. Run the probe in the environment that will actually parse the payload. In a server-rendered app, test the server and the browser separately if each can parse the response.

<table><thead><tr><th scope="col">Runtime</th><th scope="col">First version with context support</th></tr></thead><tbody><tr><th scope="row">Chrome</th><td>114</td></tr><tr><th scope="row">Firefox</th><td>135</td></tr><tr><th scope="row">Safari</th><td>18.4</td></tr><tr><th scope="row">Node.js</th><td>21.0.0</td></tr></tbody></table>

```
let hasSource = false
JSON.parse('0', (key, value, context) => {
  if (key === '') hasSource = context?.source === '0'
  return value
})
console.log(hasSource)
```

When the probe returns false, an API that sends string IDs still works with ordinary JSON.parse. If a legacy endpoint has to send bare digits, select a lossless parser before reading the body as JSON. The fetch body can only be consumed once unless you clone the Response first. Typically it is simpler to read it as text and pass the same string to the parser you selected.

## Standards and references

*   [RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259#section-6)
*   [ECMAScript JSON.parse and JSON.stringify](https://tc39.es/ecma262/multipage/structured-data.html#sec-json-object)
*   [MDN Browser Compatibility Data — JSON](https://github.com/mdn/browser-compat-data/blob/main/javascript/builtins/JSON.json)
*   [node-postgres type parsers](https://github.com/brianc/node-pg-types)
*   [mysql2 connection options](https://sidorares.github.io/node-mysql2/docs/examples/connections/create-connection)
*   [Go Decoder.UseNumber](https://pkg.go.dev/encoding/json#Decoder.UseNumber)
*   [Jackson DeserializationFeature](https://github.com/FasterXML/jackson-databind/blob/2.19/src/main/java/com/fasterxml/jackson/databind/DeserializationFeature.java)

---

## Try the Online Tools Mentioned in This Guide

- **[JSON Formatter](https://sonictoollab.com/tools/json-formatter)** — Beautify, minify, and validate JSON data

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/json-large-integer-ids). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
