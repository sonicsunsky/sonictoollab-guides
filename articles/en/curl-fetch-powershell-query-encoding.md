---
title: "GET Query Encoding in cURL, fetch, and PowerShell"
canonical_url: "https://sonictoollab.com/articles/curl-fetch-powershell-query-encoding"
date_published: "2026-12-09"
date_modified: "2026-12-09"
category: "productivity"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/curl-builder"
---

# GET Query Encoding in cURL, fetch, and PowerShell

A GET request can still return HTTP 200 after you translate it from cURL to fetch or PowerShell, even when the search filter has changed. A local echo of the raw request target and decoded parameters lets you tell encoding differences from data loss.

## Start a local request echo

Save this as echo.cjs, run node echo.cjs, and leave that terminal open. Send the requests from a second terminal. The fixture binds to 127.0.0.1:8765 and returns the method, the raw path and query, and the decoded parameter pairs in order. Stop it with Ctrl+C when finished.

```
const { createServer } = require('node:http')

createServer((request, response) => {
  const url = new URL(request.url, 'http://127.0.0.1:8765')
  response.writeHead(200, { 'Content-Type': 'application/json' })
  response.end(JSON.stringify({
    method: request.method,
    target: request.url,
    entries: [...url.searchParams],
  }))
}).listen(8765, '127.0.0.1')
```

## Pass the same raw value to all three clients

The contract is GET /echo with one q parameter whose value is A+B & C#2. In cURL, -G puts the data in the query string and --data-urlencode encodes the value. The first option, -q, skips the default config file. In Windows PowerShell, curl.exe explicitly selects the cURL executable.

```
curl.exe -q --noproxy "*" -G --data-urlencode "q=A+B & C#2" "http://127.0.0.1:8765/echo"
```

Save the fetch example as fetch-query.mjs and run node fetch-query.mjs. Give URLSearchParams the unencoded value and let it serialize the query. The last two requests show what happens when you concatenate the raw value or encode it twice.

```
const endpoint = 'http://127.0.0.1:8765/echo'
const value = 'A+B & C#2'

async function show(url) {
  const response = await fetch(url)
  console.log(response.status, JSON.stringify(await response.json()))
}

const url = new URL(endpoint)
url.searchParams.set('q', value)
await show(url)

await show(endpoint + '?q=' + value)

url.searchParams.set('q', encodeURIComponent(value))
await show(url)
```

In PowerShell, use EscapeDataString on the q value, keeping the fixed parameter name and separators outside it. Invoke-RestMethod reads the JSON response and ConvertTo-Json prints it for comparison with the other clients.

```
$endpoint = 'http://127.0.0.1:8765/echo'
$value = 'A+B & C#2'
$query = 'q=' + [Uri]::EscapeDataString($value)
Invoke-RestMethod -Method Get -Uri ($endpoint + '?' + $query) | ConvertTo-Json -Depth 4 -Compress
```

## Compare the raw query and decoded value

These examples ran on Windows on December 9, 2026 with Node.js 24.21.0, cURL 8.22.0, and Windows PowerShell 5.1.26100.9818. The echo service received five GET requests and returned HTTP 200 for all five. The table records the query after /echo? and the decoded pairs.

<table><thead><tr><th scope="col">Request</th><th scope="col">Raw query</th><th scope="col">Decoded pairs</th></tr></thead><tbody><tr><th scope="row">cURL</th><td><code>q=A%2BB+%26+C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">fetch</th><td><code>q=A%2BB+%26+C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">PowerShell</th><td><code>q=A%2BB%20%26%20C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">Raw concatenation</th><td><code>q=A+B%20&amp;%20C</code></td><td><code>[["q","A B "],[" C",""]]</code></td></tr><tr><th scope="row">Double encoding</th><td><code>q=A%252BB%2520%2526%2520C%25232</code></td><td><code>[["q","A%2BB%20%26%20C%232"]]</code></td></tr></tbody></table>

With the fixture's form-style query parser, both + and %20 represent a space and %2B preserves a literal plus. With raw concatenation, the plus becomes a space, the ampersand starts another parameter, and #2 becomes a fragment that never reaches the server. With double encoding, one decode strips the outer escaping and leaves text such as %2B in the value. Fix that case where the URL is built by removing the extra encoding step.

## Decide what to assert in a regression test

For a search API that uses the same decoding rules, assert the GET method, the /echo path, and the full list of parameter pairs. The full list catches extra parameters as well as changes to q. If your target signs the raw query, also assert the spelling and order its contract requires. This loopback run covers Node fetch, the command-line clients above, and the echo service's query parser.

When drafting a GET request in the [cURL Builder](https://sonictoollab.com/tools/curl-builder), enter the complete URL with its query already encoded. The current builder shell-quotes the whole URL. Encode the query values before entering it.

## Primary references and writing disclosure

*   [cURL — --get and --data-urlencode](https://curl.se/docs/manpage.html#-G)
*   [WHATWG URL Standard — URLSearchParams](https://url.spec.whatwg.org/#urlsearchparams)
*   [Microsoft .NET — Uri.EscapeDataString](https://learn.microsoft.com/en-us/dotnet/api/system.uri.escapedatastring)
*   [Microsoft PowerShell — Invoke-RestMethod](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod?view=powershell-5.1)

AI assisted with the local test design, drafting, and bilingual editing. The recorded results come from this local run. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[API & cURL Converter](https://sonictoollab.com/tools/curl-builder)** — Convert HTTP requests between cURL, fetch, Axios, Python, Go and PHP. Draft requests and response types from API documentation with optional AI.

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/curl-fetch-powershell-query-encoding). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
