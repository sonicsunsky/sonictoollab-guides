---
title: "排查 cURL 与 fetch 发送 POST 请求体时的换行剥离与默认请求头"
canonical_url: "https://sonictoollab.com/zh-CN/articles/curl-post-body-newlines-content-type"
date_published: "2026-12-24"
date_modified: "2026-12-24"
category: "productivity"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/curl-builder"
---

# 排查 cURL 与 fetch 发送 POST 请求体时的换行剥离与默认请求头

同一份带 CRLF 换行的 24 字节 `payload.json`，用内联 `curl -d` 或 Node `fetch()` 发送时 HMAC-SHA256 验签通过，改用 `curl -d @payload.json` 或管道 `-d @-` 后却只剩 18 字节、验签失败；若把 `-d` 换成 `--data-raw`，请求体甚至变成了字面量 `@payload.json`。而且在省略 `Content-Type` 时，`curl` 和 `fetch()` 各自补上的默认请求头也不同。

## 用本地回显服务比对字节数、请求头与签名

下面的脚本只在 `127.0.0.1` 临时随机端口监听，把请求体写入当前目录的 `payload.json`（运行结束自动删除），并用固定演示密钥 `demo-secret` 计算收到原始字节流的 HMAC-SHA256 前 12 位十六进制摘要。保存为 `check-post.mjs` 后运行 `node check-post.mjs` 即可复现。本例仅针对 HTTP POST 请求体；GET 查询参数差异请参见[《在 cURL、fetch 和 PowerShell 之间转换 GET 请求时保留查询参数》](https://sonictoollab.com/zh-CN/articles/curl-fetch-powershell-query-encoding)。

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

## 实测输出与逐项差异

2026-12-24（UTC）在 Linux 环境用 Node.js `v24.24.0` 与 `curl 8.5.0`（`libcurl/8.5.0`）运行上述脚本，实际 stdout 如下：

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

<table><thead><tr><th scope="col">客户端写法</th><th scope="col">服务端收到 Content-Type</th><th scope="col">字节数</th><th scope="col">HMAC 匹配</th></tr></thead><tbody><tr><th scope="row"><code>curl -d @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>18</td><td>否（CRLF 全被剥离）</td></tr><tr><th scope="row"><code>curl --data-raw @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>13</td><td>否（发送了字面量 @payload.json）</td></tr><tr><th scope="row"><code>curl --data-binary @payload.json</code></th><td><code>application/x-www-form-urlencoded</code></td><td>24</td><td>是（但默认头不对）</td></tr><tr><th scope="row"><code>curl --data-binary @payload.json + Content-Type</code></th><td><code>application/json</code></td><td>24</td><td>是</td></tr><tr><th scope="row"><code>curl -d "&lt;inline CRLF&gt;" + Content-Type</code></th><td><code>application/json</code></td><td>24</td><td>是（未走文件读取路径）</td></tr><tr><th scope="row"><code>fetch(url, { method: "POST", body: str })</code></th><td><code>text/plain;charset=UTF-8</code></td><td>24</td><td>是（但默认头不对）</td></tr><tr><th scope="row"><code>fetch(url, { ..., headers, body: buf })</code></th><td><code>application/json</code></td><td>24</td><td>是</td></tr></tbody></table>

## 补充实测：标准输入管道、前导 @ 与工具边界

在同一次运行中，我们还补充验证了三种常见排查误区：

*   **管道 `-d @-` 同样剥离换行：**将相同的 24 字节 CRLF JSON 通过 stdin 传给 `curl -d @-`，服务端收到 `18` 字节（`hmac12: 5b1acc6c484b`，校验失败）；换成 `curl --data-binary @-` 则完整收到 `24` 字节（`hmac12: 579532292834`，校验通过）。
*   **内联 `-d` 不会剥离换行，但会解析开头的 `@`：**直接把字符串 `@missing-file` 传给 `curl -d` 会立即退出并报错（退出码 `26`：`curl: option -d: error encountered when reading a file`）；若该路径恰好存在本地文件，`curl` 会把文件内容作为请求体发出（实测中用 `note.txt` 验证，`curl -d @note.txt` 剥离了末尾 `\n`，从 19 字节变为 18 字节）。需要原样发送以 `@` 开头的内联文本时应使用 `--data-raw`（如 `curl --data-raw '@team'` 准确收到 5 字节 `@team`）。
*   **在 SonicToolLab [cURL 请求工具](https://sonictoollab.com/zh-CN/tools/curl-builder)中需要注意的两件事：**查看 `app/pages/tools/curl-builder.vue` 可知，`build()` 使用 `-d` 内联输出 `body.value.trim()`（会去掉首尾空白及末尾换行），且**不会自动添加 `Content-Type`**；`execute()` 通过浏览器 `fetch()` 原样发送 `body.value`。如果在工具里省略 `Content-Type: application/json`，生成的 `curl` 命令会默认发 `application/x-www-form-urlencoded`，而页面内试发会默认发 `text/plain;charset=UTF-8`。另外，工具的 `escapeShell` 使用 POSIX 单引号转义（实测将 `{"note":"it's ok"}` 转为 `'{"note":"it'"'"'s ok"}'`，经 `sh` 还原一致），仅适用于 POSIX shell，不要原样粘贴到 Windows `cmd.exe`。

## 跨客户端转换 POST 请求的核对清单

1.  需要从文件或 stdin 保留原始字节与换行（例如验签 Webhook）时，用 `curl --data-binary @file` / `--data-binary @-`；在 Node 中传 `Buffer`（`readFileSync(file)`）。
2.  内联发送未知用户文本且可能以 `@` 开头时，用 `curl --data-raw` 而不是 `-d`，防止误读本地文件。
3.  永远显式设置 `Content-Type`（例如 `application/json`），不要依赖 `curl` 或 `fetch()` 各自的默认值。
4.  出现签名不匹配时，先比较字节长度和是否包含 `\r` / `\n`，再排查密钥与算法。

## 验证范围、参考来源与 AI 说明

本次实测仅覆盖 Linux 上的 `curl 8.5.0`、Node.js `v24.24.0` 内置 `fetch()` 与本地回环 HTTP 服务，未测试 Windows `cmd.exe`、PowerShell `Invoke-RestMethod` 或旧版 curl。

*   [curl 官方手册（-d / --data-raw / --data-binary）](https://curl.se/docs/manpage.html)
*   [WHATWG Fetch 规范（Body 默认 Content-Type）](https://fetch.spec.whatwg.org/#body-mixin)

AI 协助设计回环测试、编写并运行脚本、起草与编辑中英文正文；本文未经人工审阅。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[API 与 cURL 全能转换器](https://sonictoollab.com/zh-CN/tools/curl-builder)** — 在 cURL、fetch、Axios、Python、Go 与 PHP 之间转换 HTTP 请求，也可选择用 AI 从接口文档起草请求和响应类型。

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/curl-post-body-newlines-content-type)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
