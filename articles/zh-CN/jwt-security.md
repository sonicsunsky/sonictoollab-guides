---
title: "JWT 解码与安全风险"
canonical_url: "https://sonictoollab.com/zh-CN/articles/jwt-security"
date_published: "2026-05-06"
date_modified: "2026-12-09"
category: "security"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/jwt-parser"
  - "https://sonictoollab.com/zh-CN/tools/base64"
  - "https://sonictoollab.com/zh-CN/tools/urlcode"
---

# JWT 解码与安全风险

本地安全解码 JWT Header、Payload 与过期时间

100% 浏览器本地解析三段式签名 JWT/JWS，绝不上传 Token（五段式加密 JWE 需私钥解密，不在解析范围内）。

[打开本地 JWT 解码器](https://sonictoollab.com/zh-CN/tools/jwt-parser)

JSON Web Tokens (JWT) 是现代身份验证的基石。然而，它们经常被误解，从而导致严重的安全性漏洞。让我们解构 JWT 并学习如何安全地使用它。

## 1\. JWT 的三个组成部分

本解析器支持的紧凑签名 JWT/JWS 由三个点号分隔的 Base64URL 字符串组成。包括五段加密 JWE 在内的其他 JOSE 紧凑格式不在此工具的解析范围内：

*   **Header (头部)：**包含算法（如 HS256）和令牌类型。
*   **Payload (负载)：**包含“声明”或数据（如用户 ID、过期时间）。
*   **Signature (签名)：**用于验证发送者的身份，并确保消息在传输过程中未被篡改。

SonicToolLab 解析器只接受由两个点分隔的三个片段。前两个片段会先把 Base64URL 字符恢复为普通字母表并补齐填充，再按 UTF-8 解码并解析 JSON。若载荷包含 `iat`、`nbf`、`exp`，页面会显示对应时间，并使用浏览器当前时钟提示是否已过期。

## 2\. 常见误区：“JWT 是加密的”

这是最危险的误区。默认情况下，JWT 是**经过签名**的，而非**加密**的。任何能够接触到令牌的人都可以解码负载。

您可以使用我们的[JWT 解析器](https://sonictoollab.com/zh-CN/tools/jwt-parser)亲自尝试。只需粘贴一个令牌，您就能看到它携带的所有信息。这就是为什么您**绝不应该**在标准 JWT 中存储密码或 PII（个人可识别信息）等敏感数据。

本站解析器**不会**验证签名、签发者、受众、密钥或允许的算法。“未过期”只表示本地解码出的 `exp` 晚于本机时钟，并不代表令牌真实，也不代表 API 应接受它。

## 3\. 本地解析器能证明什么

本地解码可以确认前两个片段能否解析为 JSON，并帮助检查声明名称与时间戳；它不能证明令牌由谁签发，也不能证明后端应接受它。由于时钟偏差和服务端容差规则，本地时间提示也可能与服务器判断不同。

## 4\. 开发者最佳实践

1.  **始终验证：**永远不要在未验证服务器端签名的情况下信任令牌。
2.  **使用强密钥：**如果使用 HS256，请使用长且随机的密钥。
3.  **设置过期时间：**务必包含 `exp` 声明，以限制被盗令牌的有效窗口。
4.  **仅限 HTTPS：**仅通过安全通道传输令牌。

生产环境必须在服务端使用维护中的 JOSE/JWT 库，并明确限制算法、issuer、audience、密钥轮换和时钟容差。不要把真实 bearer token 粘贴到诊断页面：本站解码虽在本地完成，但令牌本身仍是凭证，仍可能被浏览器扩展、复制操作或屏幕共享泄露。

### ⚠️ 安全警告

警惕 “alg: none” 攻击。确保您的后端库明确要求使用安全的算法，并拒绝未指定算法的令牌。

## 先写清服务端验签契约

为每个消费方记录签发方、受众、算法、可信公钥来源、时间偏差容忍和必须声明。用测试签发者与测试密钥，以固定时钟签发短期令牌，经实际服务调用的验证库复跑。覆盖成功、过期、受众不符、缺少声明、公钥源不可达，并断言后续程序真正读取的主体。日志只保留原因类别，不打印令牌或个人信息。

## 用测试密钥验证轮换与缓存

演练时记录服务端当前读取的密钥快照、密钥标识和刷新时间。覆盖新旧密钥的重叠期、重叠期结束和公钥服务暂不可用。区分身份验证失败、权限不足和依赖不可用，分别处理界面提示和监控。对于临时验签依赖故障，还需核对是否出现重复跳转登录。

## 5\. 结论

如果使用得当，JWT 是实现无状态身份验证的强大工具。通过意识到它们的透明性并依赖正确的签名验证，您可以构建可扩展且安全的应用程序。

## 规范与安全来源

*   [RFC 7519 — JSON Web Token (JWT)](https://www.rfc-editor.org/rfc/rfc7519)
*   [OWASP Cheat Sheet Series — JSON Web Token](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)

## 两个都能解码的 JWT，只有一个签名匹配

比较合成的 viewer 令牌与篡改为 admin、却复用旧签名的令牌。解析器都能解码；单独执行的 Node HMAC 检查可区分签名，解析器本身没有认证能力。

记录日期：2026-11-13 · 本站制作的公开合成输入，非真实用户资料；实际操作与输出可下载复核。

### 照着做，并比较结果

1.  下载两个演示令牌；它们不是真实凭证，签名使用明确公开的演示密钥。
2.  分别粘贴到 JWT 解析器，比较 role 和 exp；演示过期时间特意设在过去。
3.  检查 jwt-results.json 中独立计算的签名结果；不能依据已解码的 role 直接授权。

<table><thead><tr><th>输入</th><th>解析器显示的 role</th><th>独立 Node HMAC 匹配</th></tr></thead><tbody><tr><td>jwt-demo.txt</td><td><code>viewer</code></td><td>是</td></tr><tr><td>jwt-tampered.txt</td><td><code>admin</code></td><td>否</td></tr></tbody></table>

两条令牌的 exp 都是 1704067200，即 2024-01-01 00:00 UTC。因此即使第一条的演示签名匹配，也不能作为当前有效凭证。

网站解析器没有执行上表的 HMAC 验证；该列来自单独的 Node crypto 检查。

### 本次能证明什么，以及不能证明什么

HMAC 匹配也不等于通过过期时间、签发者、受众及密钥策略检查。演示密钥已公开，禁止用于生产。本例用于理解解码与验签的边界，不是生产认证方案。

### 下载同一输入与结果

*   [jwt-demo.txt](https://sonictoollab.com/examples/publisher-2026-11-13/jwt-demo.txt)
*   [jwt-tampered.txt](https://sonictoollab.com/examples/publisher-2026-11-13/jwt-tampered.txt)
*   [jwt-results.json](https://sonictoollab.com/examples/publisher-2026-11-13/jwt-results.json)

[运行记录与 SHA-256](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 许可与范围](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [下载全部材料与离线校验脚本](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

解压到同一文件夹，安装 Node 后执行 node verify.mjs，可核对文件哈希、编解码、大整数行为和演示签名；Word 排版和浏览器交互仍按上文步骤检查。

[打开工具: jwt-parser](https://sonictoollab.com/zh-CN/tools/jwt-parser)

[RFC 7519: JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)

[复现有差异或发现错误？提供步骤和无敏感信息的样本，联系作者。](https://sonictoollab.com/zh-CN/contact)

---

## 体验本文对应的在线工具

- **[JWT 解析](https://sonictoollab.com/zh-CN/tools/jwt-parser)** — 在本地解码并检查 JWT 内容（不验证签名）
- **[Base64 编解码](https://sonictoollab.com/zh-CN/tools/base64)** — Base64 字符串编码解码，支持 UTF-8
- **[URL 编码/解码](https://sonictoollab.com/zh-CN/tools/urlcode)** — 对 URL 中的特殊字符进行编码和解码

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/jwt-security)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
