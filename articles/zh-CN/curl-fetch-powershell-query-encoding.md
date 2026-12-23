---
title: "在 cURL、fetch 和 PowerShell 之间转换 GET 请求时保留查询参数"
canonical_url: "https://sonictoollab.com/zh-CN/articles/curl-fetch-powershell-query-encoding"
date_published: "2026-12-09"
date_modified: "2026-12-09"
category: "productivity"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/curl-builder"
---

# 在 cURL、fetch 和 PowerShell 之间转换 GET 请求时保留查询参数

把一条 GET 请求从 cURL 改写为 fetch 或 PowerShell 后，接口可能仍返回 200，但搜索条件已经变了。用本地回显服务同时检查原始请求目标和解码后的参数，就能区分编码写法的差异与实际参数丢失。

## 启动本地回显服务

把示例保存为 echo.cjs，运行 node echo.cjs，并保留该终端。在另一个终端发请求。服务只绑定 127.0.0.1:8765，返回请求方法、原始路径与查询串，以及按顺序解码的参数对。完成后按 Ctrl+C 停止服务。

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

## 把同一个原始值交给三个客户端

目标是让 GET /echo 收到一个 q 参数，值为 A+B & C#2。cURL 用 -G 将数据放入查询串，用 --data-urlencode 编码参数值。首个选项 -q 跳过默认配置文件。此命令在 Windows PowerShell 中使用 curl.exe，以明确调用 cURL 程序。

```
curl.exe -q --noproxy "*" -G --data-urlencode "q=A+B & C#2" "http://127.0.0.1:8765/echo"
```

把 fetch 示例保存为 fetch-query.mjs，再运行 node fetch-query.mjs。让 URLSearchParams 接收未经编码的值并进行序列化。最后两次请求用来对照直接拼接和重复编码的结果。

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

在 PowerShell 中用 EscapeDataString 编码 q 的值，将固定的参数名和分隔符留在外面。Invoke-RestMethod 读取 JSON 响应，ConvertTo-Json 将结果打印出来，便于和其他客户端对照。

```
$endpoint = 'http://127.0.0.1:8765/echo'
$value = 'A+B & C#2'
$query = 'q=' + [Uri]::EscapeDataString($value)
Invoke-RestMethod -Method Get -Uri ($endpoint + '?' + $query) | ConvertTo-Json -Depth 4 -Compress
```

## 对照原始查询串和解码结果

2026-12-09 在 Windows 上用 Node.js 24.21.0、cURL 8.22.0 和 Windows PowerShell 5.1.26100.9818 运行这些示例。回显服务收到的五条请求均为 GET，客户端均收到 HTTP 200。下表记录服务端观察到的查询串（省略 /echo?）和参数对。

<table><thead><tr><th scope="col">写法</th><th scope="col">原始查询串</th><th scope="col">解码后的参数对</th></tr></thead><tbody><tr><th scope="row">cURL</th><td><code>q=A%2BB+%26+C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">fetch</th><td><code>q=A%2BB+%26+C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">PowerShell</th><td><code>q=A%2BB%20%26%20C%232</code></td><td><code>[["q","A+B &amp; C#2"]]</code></td></tr><tr><th scope="row">直接拼接</th><td><code>q=A+B%20&amp;%20C</code></td><td><code>[["q","A B "],[" C",""]]</code></td></tr><tr><th scope="row">重复编码</th><td><code>q=A%252BB%2520%2526%2520C%25232</code></td><td><code>[["q","A%2BB%20%26%20C%232"]]</code></td></tr></tbody></table>

在此服务采用的表单式查询解码规则下，+ 和 %20 都能表示空格，字面量加号则需要 %2B。直接拼接时，+ 被解码为空格，& 分出了一个额外参数，而 #2 成为 URL 片段，未发送到服务端。重复编码时，一次解码只还原了外层转义，参数值仍含 %2B 等编码文本。此时应回到构造 URL 的代码，移除多余的编码步骤。

## 把哪些字段写进回归断言

对采用相同解码规则的搜索接口，断言请求方法为 GET、路径为 /echo，并用整个参数对列表检查 q 的值及参数数量。这样还能抓住多出来的参数。若目标接口按原始查询串验签，还应按接口规定断言编码和参数顺序。本次本地验证只覆盖 Node fetch、上述命令行客户端，以及回显服务采用的查询解码规则。

用 [cURL 请求工具](https://sonictoollab.com/zh-CN/tools/curl-builder) 起草 GET 请求时，请在 URL 字段中填入已经正确编码的完整 URL。当前构建逻辑对整个 URL 加 shell 引号，查询参数的编码仍由你负责。

## 官方参考与写作说明

*   [cURL — --get and --data-urlencode](https://curl.se/docs/manpage.html#-G)
*   [WHATWG URL Standard — URLSearchParams](https://url.spec.whatwg.org/#urlsearchparams)
*   [Microsoft .NET — Uri.EscapeDataString](https://learn.microsoft.com/en-us/dotnet/api/system.uri.escapedatastring)
*   [Microsoft PowerShell — Invoke-RestMethod](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-restmethod?view=powershell-5.1)

AI 辅助设计本地验证样例、起草正文并编辑双语版本。记录的结果来自本次本地运行。[编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[API 与 cURL 全能转换器](https://sonictoollab.com/zh-CN/tools/curl-builder)** — 在 cURL、fetch、Axios、Python、Go 与 PHP 之间转换 HTTP 请求，也可选择用 AI 从接口文档起草请求和响应类型。

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/curl-fetch-powershell-query-encoding)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
