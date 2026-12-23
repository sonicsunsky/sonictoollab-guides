---
title: "在线工具的隐私架构"
canonical_url: "https://sonictoollab.com/zh-CN/articles/data-privacy"
date_published: "2026-05-06"
date_modified: "2026-12-09"
category: "security"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/ocr"
  - "https://sonictoollab.com/zh-CN/tools/pdf-converter"
  - "https://sonictoollab.com/zh-CN/tools/ai-image-editor"
---

# 在线工具的隐私架构

“在浏览器打开”和“数据留在设备上”不是同一个承诺。本文把本地转换、服务端 API、基础设施测量和广告分别说明，帮助用户判断哪些数据适合放入哪类工具。

## 1\. 纯云端工具的问题

许多在线工具要求您将文件或文本上传到服务器。这带来了多重风险：

*   **数据持久性：**您的数据会在他们的磁盘上存储多久？
*   **第三方访问：**还有谁能访问这些服务器？
*   **隐私政策漏洞：**您的“匿名”数据是否正被用于训练 AI 模型？

## 2\. 解决方案：本地浏览器处理

[Base64 转换器](https://sonictoollab.com/zh-CN/tools/base64)使用浏览器编码 API，[JSON 格式化工具](https://sonictoollab.com/zh-CN/tools/json-formatter)使用 `JSON.parse`/`JSON.stringify`。图片压缩、坐标转换和 Tesseract 标准 OCR 也在浏览器代码中处理输入，不会把载荷提交到 SonicToolLab API。

这种方案提供：

*   **不上传载荷：**页面代码及所需模型资源加载完成后，转换在本机开始。
*   **降低暴露面：**输入保留在浏览器可避免额外生成服务器端副本，但用户仍需保障浏览器与设备本身的安全。
*   **边界更清楚：**浏览器内处理仍会受内存、文件上限和格式支持影响，本地不代表没有限制。

## 3\. AI 使用的透明度

当使用 AI 功能时（例如正则解释、AI OCR 或 [AI 图片编辑](https://sonictoollab.com/zh-CN/tools/ai-image-editor)），工具会明确标注。提交的文本或图片会通过 HTTPS 经本站服务器发送给配置的 AI 服务商，同时适用该服务商的数据处理与保留条款。请勿向 AI 模式提交密钥或受监管数据。

## 4\. 本站处理方式矩阵

*   **浏览器本地：**JSON 格式化、Base64、坐标转换、图片压缩与标准 OCR 在设备上转换输入。
*   **浏览器联网：**汇率、天气和 IP 功能需要请求外部或服务端数据，查询内容与常规请求元数据会跨越网络边界；位置工具读取浏览器地理定位，并在页面本地处理坐标。
*   **云端 AI：**标有 AI 的生成、解释、翻译或编辑会把提交载荷经 SonicToolLab API 发送给配置的模型提供商。
*   **广告：**AdSense 使用显式路由白名单，仅覆盖经过人工审核的编辑文章。包括内容丰富工具在内的所有交互工具都不加载广告；登录、支付、聊天、Builder、聚合页、法律页、noindex 页面与 404 也全部排除。

## 5\. 数据流核对清单

1.  输入真实内容前，先确认操作标注为本地还是 AI。
2.  用无敏感信息的样本运行一次，并在浏览器 Network 面板检查是否上传了载荷。
3.  即便使用本地工具，也先移除 API 密钥、令牌、客户记录和文档元数据。
4.  页面加载时，托管、安全和广告服务仍可能获得 IP、User-Agent 等常规请求信息。
5.  在适用地区通过 Google 同意消息管理广告选择；广告仅出现在经过人工审核的编辑文章页。

同意管理有一部分属于账户侧控制：网站提供 Google 隐私选项入口与隐私政策后备链接，而面向欧洲经济区、英国和瑞士的认证 CMP 消息必须在 AdSense“隐私权与消息”中启用。单独放置页面链接不能替代该账户配置。

### 🔒 隐私承诺

在可行时我们优先采用本地处理，并为需要浏览器联网或 AI 处理的工具标注数据流，帮助您知情选择。

## 用合成标记核对数据流

创建含 `FLOW-TEST-042` 的合成文件。等页面加载后打开 Network，启用 Preserve log 并清空记录，再执行一次工具操作。查看请求域名、方法、类型及发起位置。除 fetch 和 XHR 外，也要考虑表单、beacon 和 WebSocket。识别模型或语言包的下载与文件正文上传要分别记录。只搜索不到标记，无法证明没有传输，因为请求可能采用二进制、压缩或加密形式。

## 区分热启动离线与冷启动，并检查产物

先加载完整运行资源再切换离线测试，之后用新会话在资源未缓存时重做。若使用在线 AI，单独用合成文件核对主动选择在线处理后的传输。最后检查实际导出文件的元数据，图像位置、文档作者和评论可能仍存在。记录测试动作和浏览器版本，方便改版后按原路径复查。

## 6\. 结论

隐私不应是一项高级付费功能，而应该是默认配置。通过选择本地优先的工具，您可以在不牺牲效率的前提下，保护您的知识产权和个人隐私。

## 政策与技术参考

*   [Google AdSense — CMP requirements](https://support.google.com/adsense/answer/13554116)
*   [MDN — Fetch API and network requests](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

## 用公开标记观察一次本地操作的数据流

编码一个无敏感信息的独特标记，观察操作期间的请求。记录区分输入内容传输与普通页面请求；验证过程中拦截了统计和广告，避免制造访问或展示。

记录日期：2026-11-13 · 本站制作的公开合成输入，非真实用户资料；实际操作与输出可下载复核。

### 照着做，并比较结果

1.  等 Base64 工具加载完成，打开浏览器开发者工具的 Network，并清空请求列表。
2.  输入 PUBLIC\_PRIVACY\_PROBE\_20261113 并编码，在请求地址和载荷中检查原标记及其 Base64 值。
3.  对照 privacy-observation.json；网站更新后可重做，不要用真实密钥进行试验。

公开测试标记

`PUBLIC_PRIVACY_PROBE_20261113`

操作后观察窗口

800 ms

观察到的请求数

0

请求中发现原标记或其 Base64

否

页面加载本身仍会请求脚本和样式，基础设施仍能看到普通连接信息；这与是否上传本次输入是两个问题。

### 本次能证明什么，以及不能证明什么

一次操作后的 800ms 观察不能为所有页面、扩展、未来版本和服务商提供认证；AI 模式另有网络边界。“未观察到本次标记传输”不等于“网站永远不发送数据”。

### 下载同一输入与结果

*   [privacy-observation.json](https://sonictoollab.com/examples/publisher-2026-11-13/privacy-observation.json)

[运行记录与 SHA-256](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 许可与范围](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [下载全部材料与离线校验脚本](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

解压到同一文件夹，安装 Node 后执行 node verify.mjs，可核对文件哈希、编解码、大整数行为和演示签名；Word 排版和浏览器交互仍按上文步骤检查。

[打开工具: base64](https://sonictoollab.com/zh-CN/tools/base64)

[Chrome DevTools: inspect network activity](https://developer.chrome.com/docs/devtools/network/)

[复现有差异或发现错误？提供步骤和无敏感信息的样本，联系作者。](https://sonictoollab.com/zh-CN/contact)

---

## 体验本文对应的在线工具

- **[OCR 文字识别](https://sonictoollab.com/zh-CN/tools/ocr)** — 识别图片中的文字内容，支持 AI 增强模式
- **[PDF 转换器](https://sonictoollab.com/zh-CN/tools/pdf-converter)** — PDF 与图片互转，支持批量处理
- **[AI 图片编辑器](https://sonictoollab.com/zh-CN/tools/ai-image-editor)** — 通过自然语言修改图片，可继续细化结果、擦除物体、调整画面比例、预览并下载。

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/data-privacy)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
