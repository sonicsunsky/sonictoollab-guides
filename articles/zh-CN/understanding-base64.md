---
title: "Base64 编码不是加密"
canonical_url: "https://sonictoollab.com/zh-CN/articles/understanding-base64"
date_published: "2026-06-22"
date_modified: "2026-12-09"
category: "encode"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/base64"
  - "https://sonictoollab.com/zh-CN/tools/jwt-parser"
  - "https://sonictoollab.com/zh-CN/tools/urlcode"
---

# Base64 编码不是加密

需要立刻在线编解码 Base64？

支持 UTF-8 文本、文件与图片，100% 浏览器本地运行，零上传免费使用。

[打开本地 Base64 工具](https://sonictoollab.com/zh-CN/tools/base64)

Base64 是互联网上最普遍的编码方案之一，但它经常被误解为一种加密形式。在这篇深度解析中，我们将探讨 Base64 到底是什么、它的底层工作原理，以及你在 Web 应用中应该（或不应该）在何时使用它。

## 1\. 什么是 Base64 编码？

本质上，Base64 是一种将二进制数据转换为文本的编码方案。它将任何二进制数据（如图片、PDF 文件或编译后的二进制程序）转换为一串可打印的 ASCII 字符。“64”代表其字母表中使用的 64 个字符：`A-Z`、`a-z`、`0-9`、`+` 和 `/`（其中 `=` 用于填充）。

为什么我们需要它？许多旧的遗留系统、像 SMTP（电子邮件）这样的协议，以及像 JSON 或 XML 这样的基于文本的格式，最初设计时都只处理纯文本。如果你试图通过这些纯文本管道发送原始二进制数据，数据很可能会损坏，因为某些字节会被错误地解释为控制字符。Base64 充当了一个安全的“包装盒”，确保数据能安然无恙地完成传输。

## 2\. 工作原理：魔法背后的数学

将数据编码为 Base64 的过程非常有趣且出人意料地简单：

1.  获取输入的二进制数据，并将位（bits）按每组 24 位（3 个字节）进行分组。
2.  将这 24 位分成四个 6 位的小组。
3.  每个 6 位小组可以表示从 0 到 63 的值 (2^6 = 64)。
4.  将这四个值分别映射到 Base64 字母表中对应的字符。

因为每 3 个字节的数据被转换为 4 个字符，所以 **Base64 编码会使数据体积增加约 33%。**在决定使用它时，这种体积开销是一个必须要考虑的关键因素。

## 3\. 本站如何正确处理 Unicode

JavaScript 的 `btoa` 与 `atob` 面向类似字节的二进制字符串，不能直接可靠处理任意 Unicode。本站先用 `TextEncoder` 把文本变成 UTF-8 字节，再转换为二进制字符串并调用 `btoa`；解码时依次执行 `atob`、构造 `Uint8Array`，最后交给 `TextDecoder`。建议用 `Hello, 世界 👋` 做测试，因为纯 ASCII 样例发现不了 Unicode 转换错误。

JWT 与 URL 常用 Base64URL：把 `+`、`/` 分别替换为 `-`、`_`，且经常省略末尾 `=`。解码器必须恢复字母表与填充。本站普通 Base64 工具和 [JWT 解析器](https://sonictoollab.com/zh-CN/tools/jwt-parser)分别处理这两种场景，避免混用。

## 4\. 常见场景与限制

*   **Data URIs：**将小图标或图片直接嵌入到 CSS 或 HTML 中（例如 `data:image/png;base64,iVBOR...`），从而减少 HTTP 请求数量。
*   **JSON 载荷：**API 经常需要在 JSON 中传输二进制数据。Base64 是在 JSON 中序列化二进制数据的标准方法。
*   **JWT (JSON Web Tokens)：**JWT 的头部和载荷都经过了 Base64Url 编码（Base64 的一种 URL 安全变体），以便它们可以安全地放在 HTTP 请求头和 URL 中传输。
*   **电子邮件附件：**MIME 标准使用 Base64 将非文本文件附加到电子邮件中。

对大文件编码时，内存中会同时出现膨胀后的字符串和中间字节数组。大体积上传通常更适合二进制传输或 multipart 表单。Base64 的价值是适配必须保持文本的容器，而不是压缩数据。

### 编码与加密的区别

一个常见的安全错误是将编码与加密混为一谈。Base64 **并不**保护你的数据。它不提供任何机密性。任何人都可以瞬间解码 Base64 字符串。永远不要使用 Base64 来“隐藏”密码或敏感的密钥。

## 区分字节编码与传输转义

取两个字节 `fb ff`。Node 中编码为标准 Base64 会得到 `+/8=`，编码为 Base64URL 则为 `-_8`。将标准串直接拼进查询字符串，接收端按表单规则处理时，开头的加号会被解读为空格。运行 `new URLSearchParams("v=+/8=").get("v")` 可以复现，使用 `new URLSearchParams({ v: "+/8=" }).toString()` 则会正确产生 `v=%2B%2F8%3D`。排查时比对解码后的字节，避免宽松解码器忽略空白后掩盖原始错误。

## 在接收端验证整个契约

在接口中明确字母表、填充和大小上限。如果要求唯一表示，可先校验编码形式，再对解码结果重新编码并比对规范文本。回归用例覆盖双字节样本、允许时的空输入、多字节 UTF‑8 和不属于该字母表的字符。有效请求断言实际字节，无效请求断言明确错误。再单独测试接近限制的文件，区分编码后请求体和解码后文件的大小。

## 5\. 一次可复现核验

在 [Base64 编码/解码工具](https://sonictoollab.com/zh-CN/tools/base64)中分别输入 ASCII、中文和 Emoji，编码后再逐一解码，确认结果与原文完全一致。这能直接验证真实 UTF-8 链路。请把输出视为便于传输的文本，不要把它当作加密或压缩。

## 规范与核验来源

*   [RFC 4648 — Base16, Base32, and Base64 Data Encodings](https://www.rfc-editor.org/rfc/rfc4648)
*   [MDN Web Docs — Base64](https://developer.mozilla.org/en-US/docs/Glossary/Base64)

## UTF-8 往返实测：检查字节，而不只看字符

把 Hello, 世界 👋 编码后再解码，检查中文和 Emoji 没有损坏；用 f、fo、foo 三个短输入检查补位以及小输入的实际开销。

记录日期：2026-11-13 · 本站制作的公开合成输入，非真实用户资料；实际操作与输出可下载复核。

### 照着做，并比较结果

1.  下载输入和结果，把原文粘贴到 Base64 工具，点击编码。
2.  逐字符比较输出，包括末尾的 =；再将结果粘回输入框，点击解码。
3.  比较解码文本和 UTF-8 字节数，不要按 Emoji 的显示宽度计算长度。

<table><thead><tr><th>原文</th><th>UTF-8 字节</th><th>Base64</th><th>解码结果</th></tr></thead><tbody><tr><td><code>f</code></td><td>1</td><td><code>Zg==</code></td><td>f</td></tr><tr><td><code>fo</code></td><td>2</td><td><code>Zm8=</code></td><td>fo</td></tr><tr><td><code>foo</code></td><td>3</td><td><code>Zm9v</code></td><td>foo</td></tr><tr><td><code>Hello, 世界 👋</code></td><td>18</td><td><code>SGVsbG8sIOS4lueVjCDwn5GL</code></td><td>Hello, 世界 👋</td></tr></tbody></table>

f、fo、foo 都编码为 4 个字符，但输入分别只有 1、2、3 字节。不要把约 33% 的开销直接套到每个短字符串。

### 本次能证明什么，以及不能证明什么

Base64 不是加密。编码长度为 4 × ceil(字节数 / 3)，“增加约 33%”仅适合较长输入。本次验证 UTF-8 文本，不代表任意二进制文件都适合按文本解码。

### 下载同一输入与结果

*   [base64-input.txt](https://sonictoollab.com/examples/publisher-2026-11-13/base64-input.txt)
*   [base64-results.json](https://sonictoollab.com/examples/publisher-2026-11-13/base64-results.json)

[运行记录与 SHA-256](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 许可与范围](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [下载全部材料与离线校验脚本](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

解压到同一文件夹，安装 Node 后执行 node verify.mjs，可核对文件哈希、编解码、大整数行为和演示签名；Word 排版和浏览器交互仍按上文步骤检查。

[打开工具: base64](https://sonictoollab.com/zh-CN/tools/base64)

[MDN: btoa and Unicode](https://developer.mozilla.org/en-US/docs/Web/API/Window/btoa)

[复现有差异或发现错误？提供步骤和无敏感信息的样本，联系作者。](https://sonictoollab.com/zh-CN/contact)

---

## 体验本文对应的在线工具

- **[Base64 编解码](https://sonictoollab.com/zh-CN/tools/base64)** — Base64 字符串编码解码，支持 UTF-8
- **[JWT 解析](https://sonictoollab.com/zh-CN/tools/jwt-parser)** — 在本地解码并检查 JWT 内容（不验证签名）
- **[URL 编码/解码](https://sonictoollab.com/zh-CN/tools/urlcode)** — 对 URL 中的特殊字符进行编码和解码

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/understanding-base64)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
