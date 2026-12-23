---
title: "为什么 PDF 只遮了一行，整页文字却都搜不到？"
canonical_url: "https://sonictoollab.com/zh-CN/articles/pdf-redaction-searchable-text"
date_published: "2026-12-23"
date_modified: "2026-12-23"
category: "workflow"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/pdf-studio"
  - "https://sonictoollab.com/zh-CN/tools/document-to-markdown"
---

# 为什么 PDF 只遮了一行，整页文字却都搜不到？

在 PDF 工作台里遮住第一页的账户编号后，下面的服务明细依然看得清，搜索 `Bilingual` 却找不到它。第二页的 `Checklist` 还能搜到。原因在于工作台把有遮挡的整页重新绘制成了图片，连框外的文字也变成了像素。

## 用三个词检查一次遮挡

1.  在空白的 [PDF 工作台](https://sonictoollab.com/zh-CN/tools/pdf-studio)中点“一键试跑 2 页示例 PDF（可测涂黑脱敏）”。保留原页序，关闭所有导出选项，点“导出 PDF”，将这份对照文件另存为 `plain.pdf`。
2.  清空预填的关键词，只填 `ACCT-8842-DEMO`，点一次“查找全部页面”。本次第一页新增一个框，第二页没有。检查黑框是否遮住账户编号，再确认下方的 `Bilingual` 在框外。保持导出选项不变，导出为 `box.pdf`。
3.  分别在新的空白工作台中打开两份下载文件。点“取消全选”，再点“读取全部页”。查看摘录中第一页的编号和服务明细，以及第二页标题里的 `Checklist`。页面仍有遮挡框时，工作台会停用原文提取。重新打开导出文件才能检查交付的副本。

## 五份导出文件分别能提取到什么

再用三份未加遮挡的原始样本，分别只开启表中列出的选项。每次都导出两页。表中列出 PDF.js 命中的测试词，空白表示去掉首尾空白后没有提取到任何文字。

<table><thead><tr><th scope="col">导出条件</th><th scope="col">第 1 页</th><th scope="col">第 2 页</th></tr></thead><tbody><tr><th scope="row">原样导出</th><td><code>ACCT-8842-DEMO</code>, <code>Bilingual</code></td><td><code>Checklist</code></td></tr><tr><th scope="row">只遮挡第一页的账户编号</th><td>空白</td><td><code>Checklist</code></td></tr><tr><th scope="row">栅格化并移除源 PDF 元数据</th><td>空白</td><td>空白</td></tr><tr><th scope="row">栅格压缩</th><td>空白</td><td>空白</td></tr><tr><th scope="row">栅格化并加入页码</th><td>仅有 1</td><td>仅有 2</td></tr></tbody></table>

如果只判断“文档能否提取出文字”，第二份和第五份都会通过。第二份的全部文字来自第二页，工作台会跳过没有文字的第一页。第五份中，工作台在铺好页面图片后才写入页码。要验证正文是否保留，请在每页各选一个应该保留的词，按页核对。

## 用 PDF.js 复核每一页

如需自动复核，在已安装 `[[email protected]](https://sonictoollab.com/cdn-cgi/l/email-protection)` 的 Node.js 24 项目中，将脚本保存为 `check.mjs`，与示例导出文件放在一起。它在本地读取一个文件，也接受标准输入。首列是页序号，`empty` 表示空白，`number only` 表示只提取到对应页码。`other text` 表示有其他文字却没找到测试词。

```
import { readFileSync } from 'node:fs'
import { fileURLToPath } from 'node:url'
import { getDocument } from 'pdfjs-dist/legacy/build/pdf.mjs'

const data = new Uint8Array(readFileSync(process.argv[2] ?? 0))
const fonts = new URL('./standard_fonts', globalThis._importMeta_.resolve('pdfjs-dist/package.json'))
const task = getDocument({ data, standardFontDataUrl: fileURLToPath(fonts) + "/" })
try {
  const pdf = await task.promise
  for (let n = 1; n <= pdf.numPages; n++) {
    const page = await pdf.getPage(n)
    const { items } = await page.getTextContent()
    const text = items.map(item => item.str ?? '').join('').trim()
    const hits = ['ACCT-8842-DEMO', 'Bilingual', 'Checklist']
      .filter(word => text.includes(word))
    console.log(n, hits.join(',') || (text === '' ? 'empty'
      : text === String(n) ? 'number only' : 'other text'))
  }
} finally {
  await task.destroy()
}
```

```
node check.mjs plain.pdf
node check.mjs box.pdf
```

第二条命令对应的遮挡副本输出如下。

```
1 empty
2 Checklist
```

## 根据缺失范围决定如何处理

*   **只有遮挡页缺字。** 如果需要摘录框外的内容，先放大检查导出的副本，确认遮挡范围，再对该副本做[本地 OCR](https://sonictoollab.com/zh-CN/tools/document-to-markdown)，逐项核对金额和编号。切勿把原页的完整文字层贴回图片下方，否则被遮挡的内容也可能被复制出来。
*   **只能提取到页码。** 页码也算文字。在“文档转 Markdown”中启用本地 OCR 后，再勾选“同时识别有文字层的页面”。该选项会用整页识别结果替换提取文字。首次使用需下载语言模型，文档在浏览器内处理。
*   **未遮挡页也缺字。** 如果原件能提取正文，保留必要的遮挡，关闭栅格化和栅格压缩，再从原件导出。若原件也找不到测试词，先检查能否选中文字，再排查扫描页、字体编码和文字分段。
*   **编号搜不到，但画面仍能读出。** 暂停交付。检查每一处出现的位置及黑框边缘。关键词查找依赖已有文字，图片里的同一编号可能被漏掉。文字提取为空也无法证明文件已彻底脱敏。

## 实测范围与来源

2026 年 12 月 23 日的本地测试使用 Node.js 24.21.0、PDF.js 6.4.299、pdf-lib 1.17.1 和 Node Canvas 适配器。测试直接调用本站的两页 CC0 合成样本生成器、关键词定位和 PDF 导出函数，在内存中重新打开五份结果，并通过标准输入运行上方脚本。

检查器按顺序拼接文字片段，区分大小写。它只验证本样本的文字提取情况。OCR 操作建议依据转换器的代码，未实测识别效果。本次也未测试浏览器下载、加密文件或元数据清理。

工作台用 pdf-lib 的 [`copyPages`](https://pdf-lib.js.org/docs/api/classes/pdfdocument#copypages) 复制本例中未栅格化的页面，用 [`drawImage`](https://pdf-lib.js.org/docs/api/classes/pdfpage#drawimage) 绘制栅格化页面。检查器通过 PDF.js 的 [`getTextContent`](https://mozilla.github.io/pdf.js/api/draft/module-pdfjsLib-PDFPageProxy.html#getTextContent)读取每页文字。

AI 辅助设计对照实验、编写并运行检查脚本，以及起草和编辑中英文正文。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[PDF 工作台](https://sonictoollab.com/zh-CN/tools/pdf-studio)** — 在浏览器中合并、拆分、重排、旋转、签署和比较 PDF，导出栅格脱敏副本。
- **[文档转 Markdown](https://sonictoollab.com/zh-CN/tools/document-to-markdown)** — 在浏览器本地提取 PDF 和 Word 文档内容，转换为可预览、编辑、复制和下载的 Markdown。

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/pdf-redaction-searchable-text)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
