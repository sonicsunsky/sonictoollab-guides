---
title: "Debug TOTP Base32, otpauth, and Clock Drift"
canonical_url: "https://sonictoollab.com/articles/debug-totp-base32-otpauth-rfc6238"
date_published: "2026-12-30"
date_modified: "2026-12-30"
category: "encode"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/totp-generator"
  - "https://sonictoollab.com/tools/urlcode"
  - "https://sonictoollab.com/tools/base64"
---

# Debug TOTP Base32, otpauth, and Clock Drift

When two 2FA implementations disagree on the same TOTP secret, the HMAC primitive is rarely at fault. The real culprits are usually non-canonical Base32 padding or trailing bits, hyphenated `algorithm=SHA-1` parameters inside `otpauth://` URIs, integer formatting that drops leading zeros (turning `005924` into `5924`), or crossing a 30-second window boundary by one millisecond. Here is a reproducible local test calling SonicToolLab’s TOTP engine against all six RFC 6238 Appendix B test timestamps.

## Four strict checks inside Base32, otpauth, and HOTP/TOTP

In SonicToolLab’s [TOTP Authenticator](https://sonictoollab.com/tools/totp-generator) (`app/utils/totp.ts`), secrets stay in memory and are computed via Web Crypto without uploading or storing keys. The parser enforces four strict rules:

*   **Base32 alphabet, padding, and zero tail bits:** strips whitespace and uppercases input against RFC 4648 (`A–Z`, `2–7`). Unpadded length modulo 8 must be in `[0, 2, 4, 5, 7]`. If any `=` appears, total length must be a multiple of 8 with the exact padding count. Leftover bits after the last full byte must equal zero (`value === 0`).
*   **`otpauth://` parameter names and hygiene:** accepts only `otpauth://totp/...`, rejects `otpauth-migration://` batch URIs, duplicate parameters (`secret`, `algorithm`, `digits`, `period`, `issuer`), and malformed percent-escapes. Per the Key URI Format, `algorithm` maps `SHA1`, `SHA256`, and `SHA512` (case-insensitive, without hyphens) to Web Crypto names.
*   **Time-step counter and defaults:** computes `Math.floor(now / (period * 1000))` encoded as an 8-byte big-endian unsigned integer. Switching algorithm (`SHA-1` vs `SHA-256`) or period (`30` vs `60`) yields unrelated codes for the same secret.
*   **String formatting for leading zeros:** dynamic truncation computes `(digest[offset..offset+3] & 0x7fffffff) % 10**digits` and pads with `padStart(digits, "0")`. Passing codes as integers silently drops leading zeros.

## Replay locally: RFC 6238 vectors and parser edge cases

Save this script as `check-totp.ts` and run `./node_modules/.bin/jiti check-totp.ts` from the repository root. It verifies all 18 RFC 6238 Appendix B vectors (6 timestamps × 3 hash algorithms), checks leading-zero output and 30-second window rollover, and tests 12 Base32 and `otpauth://` edge cases directly against `app/utils/totp.ts`.

```
// Save as check-totp.ts in the repository root and run:
// ./node_modules/.bin/jiti check-totp.ts
import { decodeBase32, parseTotpInput, importTotpKey, totpWindow, generateTotp } from "./app/utils/totp.ts";

function toBase32(buf: Buffer) {
  const alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567";
  let bits = 0, value = 0, out = "";
  for (const byte of buf) {
    value = (value << 8) | byte; bits += 8;
    while (bits >= 5) { bits -= 5; out += alphabet[(value >>> bits) & 31]; }
  }
  return bits > 0 ? out + alphabet[(value << (5 - bits)) & 31] : out;
}

const b32_20 = toBase32(Buffer.from("12345678901234567890", "ascii"));
const b32_32 = toBase32(Buffer.from("12345678901234567890123456789012", "ascii"));
const b32_64 = toBase32(Buffer.from("1234567890123456789012345678901234567890123456789012345678901234", "ascii"));

const vectors = [
  { t: 59, sha1: "94287082", sha256: "46119246", sha512: "90693936" },
  { t: 1111111109, sha1: "07081804", sha256: "68084774", sha512: "25091201" },
  { t: 1111111111, sha1: "14050471", sha256: "67062674", sha512: "99943326" },
  { t: 1234567890, sha1: "89005924", sha256: "91819424", sha512: "93441116" },
  { t: 2000000000, sha1: "69279037", sha256: "90698825", sha512: "38618901" },
  { t: 20000000000, sha1: "65353130", sha256: "77737706", sha512: "47863826" },
];

for (const v of vectors) {
  const row: string[] = [];
  for (const [alg, secret, expected] of [["SHA-1", b32_20, v.sha1], ["SHA-256", b32_32, v.sha256], ["SHA-512", b32_64, v.sha512]] as const) {
    const cfg = parseTotpInput(secret, { algorithm: alg, digits: 8, period: 30 });
    const out = await generateTotp(await importTotpKey(cfg), cfg, v.t * 1000);
    row.push(`${alg}=${out.code}(ok:${out.code === expected})`);
  }
  console.log(`T=${v.t} counter=${Math.floor(v.t / 30)} ${row.join(" ")}`);
}

const cfg6 = parseTotpInput(b32_20, { algorithm: "SHA-1", digits: 6, period: 30 });
const key6 = await importTotpKey(cfg6);
console.log("T=1234567890 6d:", await generateTotp(key6, cfg6, 1234567890 * 1000));
console.log("T=59.999s:", totpWindow(30, 59999), await generateTotp(key6, cfg6, 59999));
console.log("T=60.000s:", totpWindow(30, 60000), await generateTotp(key6, cfg6, 60000));

for (const inp of ["JBSWY3DPEBLW64TMMQ======", " jbsw y3dp eblw 64tm mq ", "JBSWY3DPEBLW64TMMQ=", "JBS", "JBSWY3DPEBLW64TMMR", "JBSWY3D0"]) {
  try { console.log("B32 PASS", inp, decodeBase32(inp).length); } catch (e: any) { console.log("B32 ERR", inp, e.code); }
}

for (const uri of [
  `otpauth://totp/Example:alice%40example.com?secret=${b32_20}&algorithm=SHA1&digits=8&period=30`,
  `otpauth://totp/Example:alice?secret=${b32_20}&algorithm=SHA-1`,
  `otpauth://totp/Example:alice?secret=${b32_20}&secret=${b32_20}`,
  "otpauth-migration://offline?data=CjEK",
  `otpauth://totp/Example:100%?secret=${b32_20}`,
  `otpauth://totp/Example:alice?secret=${b32_32}&algorithm=sha256&digits=6`,
]) {
  try { console.log("URI PASS", parseTotpInput(uri)); } catch (e: any) { console.log("URI ERR", e.code); }
}
```

## Measured output and RFC 6238 matrix

Executed on 2026-12-30 (UTC) on Linux with Node.js `v24.24.0`. All 18 official RFC 6238 vectors matched (`ok:true`). Key output from the full run:

```
T=59 counter=1 SHA-1=94287082(ok:true) SHA-256=46119246(ok:true) SHA-512=90693936(ok:true)
T=1111111109 counter=37037036 SHA-1=07081804(ok:true) SHA-256=68084774(ok:true) SHA-512=25091201(ok:true)
T=1111111111 counter=37037037 SHA-1=14050471(ok:true) SHA-256=67062674(ok:true) SHA-512=99943326(ok:true)
T=1234567890 counter=41152263 SHA-1=89005924(ok:true) SHA-256=91819424(ok:true) SHA-512=93441116(ok:true)
T=2000000000 counter=66666666 SHA-1=69279037(ok:true) SHA-256=90698825(ok:true) SHA-512=38618901(ok:true)
T=20000000000 counter=666666666 SHA-1=65353130(ok:true) SHA-256=77737706(ok:true) SHA-512=47863826(ok:true)

T=1234567890 SHA-1 6-digit: { code: '005924', counter: 41152263 }
T=1111111109 SHA-1 6-digit: { code: '081804', counter: 37037036 }
T=59.999s window: { counter: 1, remaining: 1 } code: 287082
T=60.000s window: { counter: 2, remaining: 30 } code: 359152
T=59s period=60: 755224 (counter=0) vs period=30: 287082 (counter=1)
Same secret at T=1234567890 (6d): SHA-1=005924 vs SHA-256=829826
```

<table><thead><tr><th scope="col">Case</th><th scope="col">Result</th><th scope="col">Why it behaves that way</th></tr></thead><tbody><tr><th scope="row"><code>JBSWY3DPEBLW64TMMQ======</code></th><td>PASS (11 B)</td><td>Canonical padding decodes to 48656c6c6f20576f726c64 (Hello World)</td></tr><tr><th scope="row"><code>jbsw y3dp eblw 64tm mq</code></th><td>PASS (11 B)</td><td>Spaces, lowercase, and omitted trailing = are normalized</td></tr><tr><th scope="row"><code>JBSWY3DPEBLW64TMMQ=</code></th><td>ERR (<code>secret</code>)</td><td>Partial padding present; total length is not a multiple of 8</td></tr><tr><th scope="row"><code>JBS</code></th><td>ERR (<code>secret</code>)</td><td>Length mod 8 equals 3, invalid RFC 4648 Base32 group</td></tr><tr><th scope="row"><code>JBSWY3DPEBLW64TMMR</code></th><td>ERR (<code>secret</code>)</td><td>18 chars hold 90 bits (11 B + 2 pad bits); Q→R sets a non-zero tail bit</td></tr><tr><th scope="row"><code>JBSWY3D0</code></th><td>ERR (<code>secret</code>)</td><td>Digit 0 is outside RFC 4648 Base32 (A–Z, 2–7)</td></tr><tr><th scope="row"><code>algorithm=SHA1</code> / <code>sha256</code></th><td>PASS</td><td>Case-insensitive mapping to SHA-1 and SHA-256</td></tr><tr><th scope="row"><code>algorithm=SHA-1</code></th><td>ERR (<code>algorithm</code>)</td><td>Key URI format omits hyphens; use SHA1 instead of SHA-1</td></tr><tr><th scope="row"><code>secret=...&amp;secret=...</code></th><td>ERR (<code>uri</code>)</td><td>Duplicate query keys rejected to avoid parser disagreement</td></tr><tr><th scope="row"><code>otpauth-migration://...</code></th><td>ERR (<code>migration</code>)</td><td>Batch migration URI must be split into single otpauth://totp entries</td></tr><tr><th scope="row"><code>Example:100%</code></th><td>ERR (<code>uri</code>)</td><td>Unencoded % fails strict percent-encoding validation</td></tr></tbody></table>

## Fast triage order when TOTP codes disagree

1.  **Check Unix time and `period` first:** a 1 ms step from `59.999 s` to `60.000 s` flips `counter` from `1` to `2`, and `period=30` vs `60` produces different counters at `T=59 s`.
2.  **Compare `algorithm` and `digits`:** with the same 20-byte RFC secret at `T=1234567890`, `SHA-1` yields `005924` while `SHA-256` yields `829826`. Always verify string formatting preserves leading zeros.
3.  **Inspect URI encoding and Base32 characters:** check `@` and `%` escaping with [URL Encoder & Decoder](https://sonictoollab.com/tools/urlcode) (`%40` in the test URI), and avoid confusing Base32 with Base64—see [Base64 Encoding Is Not Encryption](https://sonictoollab.com/articles/understanding-base64).
4.  **Keep secrets out of exceptions and logs:** `TotpError` throws only fixed codes (`secret`, `uri`, `algorithm`) so invalid inputs never leak seed material into telemetry.

## Scope, specifications, and AI disclosure

All runs used public RFC 6238 test seeds and synthetic `otpauth://` strings under Node.js `v24.24.0` Web Crypto. No real account secrets were used, and QR image scanning or lenient mobile app quirks were outside this run.

*   [RFC 6238 (TOTP specification and Appendix B test vectors)](https://www.rfc-editor.org/rfc/rfc6238)
*   [RFC 4648 Section 6 (Base32 encoding)](https://www.rfc-editor.org/rfc/rfc4648#section-6)
*   [Google Authenticator Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format)

AI assisted with test script design, running local verification, and drafting and editing both editions. This article has not been human-reviewed. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[TOTP Authenticator](https://sonictoollab.com/tools/totp-generator)** — Generate time-based 2FA codes locally from a Base32 secret, otpauth link or QR image. No secret storage.
- **[URL Encoder/Decoder](https://sonictoollab.com/tools/urlcode)** — Encode and decode special characters in URLs
- **[Base64 Converter](https://sonictoollab.com/tools/base64)** — Base64 encoding and decoding, supports UTF-8

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/debug-totp-base32-otpauth-rfc6238). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
