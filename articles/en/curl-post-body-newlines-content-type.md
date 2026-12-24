---
title: "cURL -d vs --data-binary vs fetch POST Bodies"
canonical_url: "https://sonictoollab.com/articles/curl-post-body-newlines-content-type"
date_published: "2026-12-24"
date_modified: "2026-12-24"
category: "productivity"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/curl-builder"
---

# cURL -d vs --data-binary vs fetch POST Bodies

Send the same 24-byte CRLF-formatted `payload.json` with inline `curl -d` or Node `fetch()` and the HMAC-SHA256 signature passes. Switch to `curl -d @payload.json` or piped `-d @-` and the server receives 18 bytes with a broken signature. Swap `-d` for `--data-raw` and curl sends the literal text `@payload.json`. Leave out `Content-Type`, and curl and `fetch()` invent two different defaults.

## Compare wire bytes, headers, and HMAC on loopback

Save this script as `check-post.mjs` and run `node check-post.mjs`. It binds to an ephemeral port on `127.0.0.1`, writes a temporary `payload.json` (removed on exit), and returns the received `Content-Type`, byte length, raw body, and first 12 hex characters of HMAC-SHA256 using the demo key `demo-secret`. For GET query parameters instead of POST bodies, see [GET Query Encoding in cURL, fetch, and PowerShell](https://sonictoollab.com/articles/curl-fetch-powershell-query-encoding).

```
import { createServer } from "node:http";
import { createHmac } from "node:crypto";
import { writeFileSync, readFileSync, unlinkSync } from "node:fs";
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const execFileAsync = promisify(execFile);
const payload = '{\r\n  "msg": "line1"\r\n}\r\n';
const file = "payload.json";
writeFileSync(file, payload);

const sig = (buf) =>
  createHmac("sha256", "demo-secret").update(buf).digest("hex").slice(0, 12);

const server = createServer((req, res) => {
  const chunks = [];
  req.on("data", (c) => chunks.push(c));
  req.on("end", () => {
    const raw = Buffer.concat(chunks);
    res.writeHead(200, { "content-type": "application/json" });
    res.end(JSON.stringify({
      ct: req.headers["content-type"] ?? null,
      bytes: raw.length,
      hmac12: sig(raw),
      body: raw.toString("utf8"),
    }));
  });
});

await new Promise((r) => server.listen(0, "127.0.0.1", r));
const url = `http://127.0.0.1:${server.address().port}/hook`;
console.log("expected bytes=" + Buffer.byteLength(payload) + " hmac12=" + sig(Buffer.from(payload)));

const cases = [
  ["curl -d @file", ["-X", "POST", "-d", `@${file}`]],
  ["curl --data-raw @file", ["-X", "POST", "--data-raw", `@${file}`]],
  ["curl --data-binary @file", ["-X", "POST", "--data-binary", `@${file}`]],
  ["curl --data-binary @file +CT", ["-X", "POST", "-H", "Content-Type: application/json", "--data-binary", `@${file}`]],
  ["curl -d inline +CT", ["-X", "POST", "-H", "Content-Type: application/json", "-d", payload]],
];
for (const [label, args] of cases) {
  const { stdout } = await execFileAsync("curl", ["-q", "-sS", ...args, url], { encoding: "utf8" });
  console.log(label, stdout);
}
const f1 = await fetch(url, { method: "POST", body: readFileSync(file, "utf8") });
console.log("fetch string (no CT)", await f1.text());
const f2 = await fetch(url, {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: readFileSync(file),
});
console.log("fetch Buffer +CT", await f2.text());

server.close();
unlinkSync(file);
```

## Measured output and per-mode differences

Executed on 2026-12-24 (UTC) on Linux with Node.js `v24.24.0` and `curl 8.5.0` (`libcurl/8.5.0`). Exact stdout:

```
expected bytes=24 hmac12=579532292834
curl -d @file {"ct":"application/x-www-form-urlencoded","bytes":18,"hmac12":"5b1acc6c484b","body":"{  \"msg\": \"line1\"}"}
curl --data-raw @file {"ct":"application/x-www-form-urlencoded","bytes":13,"hmac12":"4711b1e9dcb9","body":"@payload.json"}
curl --data-binary @file {"ct":"application/x-www-form-urlencoded","bytes":24,"hmac12":"579532292834","body":"{\r\n  \"msg\": \"line1\"\r\n}\r\n"}
curl --data-binary @file +CT {"ct":"application/json","bytes":24,"hmac12":"579532292834","body":"{\r\n  \"msg\": \"line1\"\r\n}\r\n"}
curl -d inline +CT {"ct":"application/json","bytes":24,"hmac12":"579532292834","body":"{\r\n  \"msg\": \"line1\"\r\n}\r\n"}
fetch string (no CT) {"ct":"text/plain;charset=UTF-8","bytes":24,"hmac12":"579532292834","body":"{\r\n  \"msg\": \"line1\"\r\n}\r\n"}
fetch Buffer +CT {"ct":"application/json","bytes":24,"hmac12":"579532292834","body":"{\r\n  \"msg\": \"line1\"\r\n}\r\n"}
```

<table><thead><tr><th scope="col">Invocation</th><th scope="col">Received Content-Type</th><th scope="col">Bytes</th><th scope="col">HMAC match</th></tr></thead><tbody><tr><th scope="row"><code>curl -d @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>18</td><td>No (CRLF stripped)</td></tr><tr><th scope="row"><code>curl --data-raw @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>13</td><td>No (sent literal @payload.json)</td></tr><tr><th scope="row"><code>curl --data-binary @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>24</td><td>Yes (wrong default header)</td></tr><tr><th scope="row"><code>curl --data-binary @payload.json + Content-Type</code></th><td><code>application/json</code></td><td>24</td><td>Yes</td></tr><tr><th scope="row"><code>curl -d "&lt;inline CRLF&gt;" + Content-Type</code></th><td><code>application/json</code></td><td>24</td><td>Yes (inline argument)</td></tr><tr><th scope="row"><code>fetch(url, { method: "POST", body: str })</code></th><td><code>text/plain;charset=UTF-8</code></td><td>24</td><td>Yes (wrong default header)</td></tr><tr><th scope="row"><code>fetch(url, { ..., headers, body: buf })</code></th><td><code>application/json</code></td><td>24</td><td>Yes</td></tr></tbody></table>

## Companion checks: stdin pipes, leading @, and builder limits

Three companion checks from the same run catch the edge cases that show up during webhook debugging:

*   **Piping into `-d @-` strips newlines too:** piping the 24-byte CRLF payload into `curl -d @-` delivered `18` bytes (`hmac12: 5b1acc6c484b`, mismatch). Switching to `curl --data-binary @-` delivered all `24` bytes (`hmac12: 579532292834`, match).
*   **Inline `-d` keeps newlines, yet still treats leading `@` as a file read:** passing `@missing-file` to `curl -d` exited with code `26` (`curl: option -d: error encountered when reading a file`). When the file exists locally, `-d` uploads its contents with newlines stripped (`note.txt` shrank from 19 bytes to 18 bytes in our run). Use `--data-raw` whenever inline text begins with `@` (`curl --data-raw '@team'` delivered the exact 5 bytes `@team`).
*   **Two specifics when using SonicToolLab’s [cURL Builder](https://sonictoollab.com/tools/curl-builder):** in `app/pages/tools/curl-builder.vue`, `build()` emits inline `-d` with `body.value.trim()` (stripping leading/trailing whitespace and any trailing newline) and does **not** inject a default `Content-Type` header, while `execute()` passes untrimmed `body.value` to `fetch()`. Always add `Content-Type: application/json` explicitly so both paths agree. Note also that `escapeShell` uses POSIX single-quote escaping (verified with `sh` on `{"note":"it's ok"}` → `'{"note":"it'"'"'s ok"}'`), which is not valid for Windows `cmd.exe`.

## Checklist when translating POST requests

1.  When byte-exact newlines matter (such as webhook HMAC checks) and input comes from a file or stdin, use `curl --data-binary @file` or `--data-binary @-`, and send a `Buffer` in Node `fetch()`.
2.  When sending untrusted inline strings that could start with `@`, prefer `curl --data-raw` over `-d` to avoid unintended local file reads.
3.  Always declare `Content-Type` explicitly (such as `application/json`) instead of relying on client defaults.
4.  When signatures fail, compare received byte length and CR/LF presence before inspecting keys or hashing code.

## Scope, references, and AI disclosure

This run covers `curl 8.5.0` and Node.js `v24.24.0` built-in `fetch()` against a local loopback HTTP server on Linux. It did not test Windows `cmd.exe`, PowerShell `Invoke-RestMethod`, or other curl releases.

*   [curl manual (-d, --data-raw, --data-binary)](https://curl.se/docs/manpage.html)
*   [WHATWG Fetch Standard (default Body Content-Type)](https://fetch.spec.whatwg.org/#body-mixin)

AI assisted with loopback test design, writing and running the script, and drafting and editing both editions. This article has not been human-reviewed. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[API & cURL Converter](https://sonictoollab.com/tools/curl-builder)** — Convert HTTP requests between cURL, fetch, Axios, Python, Go and PHP. Draft requests and response types from API documentation with optional AI.

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/curl-post-body-newlines-content-type). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
