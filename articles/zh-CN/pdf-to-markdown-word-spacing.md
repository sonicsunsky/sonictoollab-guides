---
title: "排查 PDF 转 Markdown 后的空格丢失与意外换行"
canonical_url: "https://sonictoollab.com/zh-CN/articles/pdf-to-markdown-word-spacing"
date_published: "2026-12-23"
date_modified: "2026-12-23"
category: "productivity"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/document-to-markdown"
---

# 排查 PDF 转 Markdown 后的空格丢失与意外换行

PDF 上写着“Lot 42”，转成 Markdown 后却搜不到这串文字。先分别搜 `Lot` 和 `42`。如果两段都在，打开 Markdown 源文件，看看中间是空格、换行，还是两个字符直接相连。

## 先定位分隔符在哪一步发生变化

1.  选一行能框选复制的横排文字，记下页码和相邻字段。将这行粘贴到纯文本编辑器，开启空白字符显示。阅读器复制时也可能推断空格，这一步只提供对照。
2.  用 [文档转 Markdown](https://sonictoollab.com/zh-CN/tools/document-to-markdown) 转换同一份文件。对照源码和本站预览。本站会把段落内的单个换行渲染为可见换行，例如源码中以换行分隔的 Lot 和 42 会显示在两行。其他 Markdown 阅读器可能把它显示为空格。要判断文件里实际用了什么分隔符，请看源码。
3.  如果能调试转换器，在调用 `pdfTextToLines` 前查看 `content.items`。若同一个 `str` 已是 `Lot42`，片段之间的间距规则就无从补空格。如果是两个片段，再检查下面的数值。

## 从前一段的右边缘量起

在这个从左到右的样本里，Lot 从 x = 10 开始，宽 30，右边缘在 40。若 42 从 43 开始，间距只有 3。两个起点相差 33，直接用这个差值会把文字本身的宽度也算进去。

第二段高度为 25。工具先判断前一段是否标记了换行，或纵向位移的绝对值是否超过 11.25（25 × 0.45）。若仍在同一行，横向间距必须严格大于 3（25 × 0.12）才补空格。下面的代码还保留了两个阈值的下限。它们是本站的判断规则，换一个提取器，结果可能不同。

## 用五组输入复现边界

将整段代码粘贴到空白页的浏览器控制台或 Node.js 交互环境。这个简化版只处理两个非空、首尾无空白、无需 Markdown 转义的片段。输出依次是横向间距、纵向位移、前段换行标记和 JSON 字符串。

```
function pdfTextToLines([a, b]) {
  const dy = Math.abs(b.transform[5] - a.transform[5])
  const gap = b.transform[4] - (a.transform[4] + a.width)
  const h = Math.abs(b.height)
  if (a.hasEOL || dy > Math.max(2, h * 0.45))
    return a.str + "\n" + b.str
  return a.str + (gap > Math.max(1, h * 0.12) ? " " : "") + b.str
}

const cases = [
  [3, 0, false],
  [4, 0, false],
  [4, 11, false],
  [4, 12, false],
  [3, 0, true]
]
for (const [gap, dy, eol] of cases) {
  const a = { str: "Lot", width: 30, height: 25,
    transform: [25, 0, 0, 25, 10, 80], hasEOL: eol }
  const b = { str: "42", width: 20, height: 25,
    transform: [25, 0, 0, 25, 40 + gap, 80 - dy] }
  console.log(gap, dy, eol, JSON.stringify(pdfTextToLines([a, b])))
}
```

## 实测结果与修复选择

2026 年 12 月 21 日，在 Node.js 24.21.0 中分别运行本站的 `pdfTextToLines` 和上面的简化版，五组输出逐项一致。这里的 `\n` 表示一个真实换行符。

```
3 0 false "Lot42"
4 0 false "Lot 42"
4 11 false "Lot 42"
4 12 false "Lot\n42"
3 0 true "Lot\n42"
```

*   **前两行只差一个单位。**先核对字段定义。若 Lot 是标签，42 是值，就在这处补空格。若 Lot42 是完整编号，拆开反而会破坏精确匹配。
*   **第三、四行横向间距相同。**对照原页，确认 42 属于同一行后再合并。若它来自下一行，保留记录边界。整篇替换换行可能把两条记录拼在一起。
*   **末行与首行位置相同。**前段的换行标记已足以分行。调整空格阈值无法修复这一例。修改后重新搜索完整字段，并检查下一条记录是否仍独立。

## 验证范围与来源

本次直接构造了文本片段，未解析 PDF 文件，也未测试浏览器转换、OCR、旋转文字或多栏阅读顺序。若整页无法选中文字，先检查是否只有扫描图像，参见[文字识别指南](https://sonictoollab.com/zh-CN/articles/modern-ocr)。

字段定义见 [PDF.js TextItem](https://mozilla.github.io/pdf.js/api/draft/module-pdfjsLib.html#~TextItem)。本次核对了 pdfjs-dist 6.4.299 的类型声明和本站实现 `app/utils/pdf-to-markdown.ts`。

AI 协助设计测试、编写示例、起草和编辑中英文正文。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[文档转 Markdown](https://sonictoollab.com/zh-CN/tools/document-to-markdown)** — 在浏览器本地提取 PDF 和 Word 文档内容，转换为可预览、编辑、复制和下载的 Markdown。

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/pdf-to-markdown-word-spacing)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
