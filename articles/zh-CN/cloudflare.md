---
title: "Nuxt 部署到 Cloudflare Pages"
canonical_url: "https://sonictoollab.com/zh-CN/articles/cloudflare"
date_published: "2025-11-20"
date_modified: "2026-12-09"
category: "deployment"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/curl-builder"
  - "https://sonictoollab.com/zh-CN/tools/ip"
---

# Nuxt 部署到 Cloudflare Pages

本站采用 Nuxt 4 混合部署：公开页面预渲染到 `dist`，Pages Function 只把 `/api` 请求交给 Nitro。这样可以减少运行时工作，但也意味着 `404.html`、`robots.txt`、重定向和响应头都属于应用正确性的一部分。

## 1\. 为什么选择 Cloudflare Pages 部署 Nuxt？

仓库使用 Nitro 的 `cloudflare-pages` 预设构建。路由规则预渲染公开页面，并让服务端 API 保持动态。生成的 Pages Function 只声明 `/api` 和 `/api/*`，普通 HTML 与哈希资源直接作为静态文件交付。

*   **静态交付：**HTML、JavaScript、CSS、站点地图和政策文件来自 `dist`。
*   **动态 API：**身份、支付、AI 等服务端接口经过 Function，并计入适用的 Workers 限制。
*   **运行时绑定：**D1 等变量来自 Cloudflare 请求上下文，生产环境不能只假设 `process.env` 一定存在。

## 2\. 边缘缓存与 Cache-Control

带哈希的 Nuxt 资源适合长期缓存，因为内容变化会产生新文件名；HTML 和政策文件则需要更短、更明确的缓存。本项目为 `/robots.txt` 设置一小时缓存并要求重新验证，预渲染 HTML 采用 Pages 静态资源行为。

### 🚀 优化技巧

不要把同一个缓存头套到所有路由。账户状态、结账响应和 API 输出与不可变资源有不同的隐私和新鲜度要求。发布后应分别检查唯一部署 URL 与自定义域名的响应头。

## 3\. 404 与 robots.txt 陷阱

Cloudflare Pages 文档说明：如果没有顶层 `404.html`，项目会按单页应用处理，未知路径回退首页并返回 200。这会让缺失的 `/robots.txt` 变成 HTML，也让不存在的 URL 看起来可索引。修复方式是发布真正的顶层 404、把 robots 预渲染到输出，并在 `_redirects` 中显式声明旧路径跳转。

## 4\. 发布验证清单

1.  构建后检查 `dist/404.html`、`dist/robots.txt`、`dist/_headers` 和 `dist/_redirects`。
2.  使用普通 UA、Googlebot 和 Mediapartners 核对 robots 返回 200、`text/plain`、有效规则和站点地图地址。
3.  确认旧的 `/en/...` 以 301 跳到默认英文路径，任意未知路径返回 404。
4.  对比部署 URL 和自定义域名的状态、当前资源哈希与真实工具交互。
5.  完成后再做 Search Console 实时检查和代表页面索引请求。

## 5\. 边缘安全

Cloudflare 提供网络安全能力，但部署本身并不保证可用性。WAF 功能、限流、身份验证、密钥管理和应用层校验都需要根据套餐主动配置并测试。

## 分别验证部署域与正式域

保存提交号、唯一 Pages 部署域名和正式自定义域名。对两个地址请求同一个新文章路径，先看 HTTP 状态与类型，再查找本次新增的完整句子并核对 canonical。可以用 `curl -sS -D headers.txt -o body.html` 分开保存响应头和正文。部署成功只证明生成了可检查的产物，正式站读到的内容还取决于路由和缓存。

## 按症状定位发布链路

部署域新、正式域旧，先查生产别名、重定向和缓存。两边都旧，核对被上传的输出目录与提交。正文新而工具不能启动，就检查正文引用的实际静态文件。再用无凭证且回执稳定的 API 探针验证动态路由。本站十二月发布时两域的 robots 均指向新 sitemap index，旧的健康检查仍匹配旧地址。对照构建产物与两份真实响应后，修正了检查条件。

## 结论

Cloudflare Pages 与 Workers 是 Nuxt 的一种部署选择。应根据应用需求评估构建限制、Worker 配额、绑定、可观测性、区域依赖和成本。

## 官方参考

*   [Cloudflare Pages — Nuxt](https://developers.cloudflare.com/pages/framework-guides/deploy-a-nuxt-site/)
*   [Cloudflare Pages Limits](https://developers.cloudflare.com/pages/platform/limits/)
*   [Pages Functions Pricing](https://developers.cloudflare.com/pages/functions/pricing/)

### 相关文章

[Nuxt Framework

Nuxt 4 Guide

](https://sonictoollab.com/zh-CN/articles/nuxt-4-guide)

## 逐项检查策略文件、旧路径跳转和真实 404

成功部署还应把策略文件按文本返回、正确跳转已知旧路径，并为不存在路径返回 404。记录逐项检查这些行为，而不是把控制台部署成功当成页面正确交付的证明。

记录日期：2026-11-13 · 本站制作的公开合成输入，非真实用户资料；实际操作与输出可下载复核。

### 照着做，并比较结果

1.  请求 /robots.txt、/ads.txt，检查状态码与 Content-Type，确认返回的是预期文本而不是应用页面。
2.  对 /en/tools/base64?source=public-example 使用 curl -I，先不跟随跳转，检查记录中的 Location。
3.  请求明确不存在的路径并确认 HTTP 404，再对照 http-observations.json，在实际要发布的部署上重复验证。

<table><thead><tr><th>请求路径</th><th>HTTP</th><th>Content-Type</th><th>Location</th></tr></thead><tbody><tr><td><code>/articles/developer-productivity</code></td><td>200</td><td>text/html; charset=utf-8</td><td>—</td></tr><tr><td><code>/tools/json-formatter</code></td><td>200</td><td>text/html; charset=utf-8</td><td>—</td></tr><tr><td><code>/robots.txt</code></td><td>200</td><td>text/plain; charset=utf-8</td><td>—</td></tr><tr><td><code>/ads.txt</code></td><td>200</td><td>text/plain; charset=utf-8</td><td>—</td></tr><tr><td><code>/en/tools/base64?source=public-example</code></td><td>301</td><td>text/plain;charset=UTF-8</td><td>/tools/base64?source=public-example</td></tr><tr><td><code>/__publisher_example_missing_20261113</code></td><td>404</td><td>text/html; charset=utf-8</td><td>—</td></tr></tbody></table>

### 本次能证明什么，以及不能证明什么

HTTP 200 不能说明缓存命中率，也不能证明 Worker 未执行。不可变部署域名可能刻意 noindex，同时保留正式 canonical；平台或路由变化后应重新检查。

### 下载同一输入与结果

*   [http-observations.json](https://sonictoollab.com/examples/publisher-2026-11-13/http-observations.json)

[运行记录与 SHA-256](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 许可与范围](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [下载全部材料与离线校验脚本](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

解压到同一文件夹，安装 Node 后执行 node verify.mjs，可核对文件哈希、编解码、大整数行为和演示签名；Word 排版和浏览器交互仍按上文步骤检查。

[Cloudflare Pages: redirects](https://developers.cloudflare.com/pages/configuration/redirects/)[Cloudflare Pages: headers](https://developers.cloudflare.com/pages/configuration/headers/)

[复现有差异或发现错误？提供步骤和无敏感信息的样本，联系作者。](https://sonictoollab.com/zh-CN/contact)

---

## 体验本文对应的在线工具

- **[API 与 cURL 全能转换器](https://sonictoollab.com/zh-CN/tools/curl-builder)** — 在 cURL、fetch、Axios、Python、Go 与 PHP 之间转换 HTTP 请求，也可选择用 AI 从接口文档起草请求和响应类型。
- **[IP 查询](https://sonictoollab.com/zh-CN/tools/ip)** — 查询详细的 IP 信息，包括地理位置和 ISP

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/cloudflare)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
