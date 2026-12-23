---
title: "Why a Redacted PDF Page Loses Searchable Text"
canonical_url: "https://sonictoollab.com/articles/pdf-redaction-searchable-text"
date_published: "2026-12-23"
date_modified: "2026-12-23"
category: "workflow"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/pdf-studio"
  - "https://sonictoollab.com/tools/document-to-markdown"
---

# Why a Redacted PDF Page Loses Searchable Text

Cover the account reference on page 1 in PDF Studio. You can still read the line item below it, but a text search misses `Bilingual`. On page 2, `Checklist` still turns up. Studio rebuilds the entire marked page as an image, so even words outside the box become pixels.

## Check one box with three search terms

1.  Open an empty [PDF Studio](https://sonictoollab.com/tools/pdf-studio) and choose **Try a sample 2-page PDF (redaction ready)**. Keep the original order and all export options off. Click **Export PDF** and save this control as `plain.pdf`.
2.  Replace both prefilled keywords with just `ACCT-8842-DEMO`. Click **Find on all pages** once. This run added one box on page 1 and none on page 2. Check that the box covers the reference and leaves `Bilingual` below it visible. Export as `box.pdf` with the same settings.
3.  Reopen each download in its own empty Studio tab. Choose **Clear selection**, then **Read all pages**. Look for the reference and line item on page 1 and `Checklist` in the page 2 heading. Studio disables source text extraction while boxes are present. Reopening the export lets you inspect the copy you would deliver.

## What survived in five exports

For the last three rows, start each time with a fresh, unmarked sample. Enable only the options shown and export both pages. The table lists the test words PDF.js found. Empty means the entire extracted string was blank after trimming.

<table><thead><tr><th scope="col">Export settings</th><th scope="col">Page 1</th><th scope="col">Page 2</th></tr></thead><tbody><tr><th scope="row">Plain export</th><td><code>ACCT-8842-DEMO</code>, <code>Bilingual</code></td><td><code>Checklist</code></td></tr><tr><th scope="row">One box over the reference on page 1</th><td>Empty</td><td><code>Checklist</code></td></tr><tr><th scope="row">Flatten pages and remove source metadata</th><td>Empty</td><td>Empty</td></tr><tr><th scope="row">Compress as images</th><td>Empty</td><td>Empty</td></tr><tr><th scope="row">Flatten pages and add page numbers</th><td>Only 1</td><td>Only 2</td></tr></tbody></table>

A check for any text anywhere in the file passes both the second and fifth exports. In the second, all the text comes from page 2. Studio skips the empty first page in its excerpts. In the fifth, Studio draws the numbers after placing the page images. To check body text, pick a word that should survive on each page and check it on that page.

## Repeat the check page by page with PDF.js

For an automated check, save this as `check.mjs` alongside the sample exports in a Node.js 24 project with `[[email protected]](https://sonictoollab.com/cdn-cgi/l/email-protection)` installed. It reads one local file or standard input. The first column is the page position. The checker reports matching terms, `empty`, `number only` for the page’s own number, or `other text` if different text survived.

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

The copy with one box produced this output.

```
1 empty
2 Checklist
```

## Choose the next step by the pages affected

*   **Only the marked page lost text.** To recover visible lines, zoom in and check the masks on the export first. Run [local OCR](https://sonictoollab.com/tools/document-to-markdown) on that copy and verify amounts and identifiers. Pasting the original text layer behind the image can make covered content copyable again.
*   **Only page numbers survived.** A number counts as text. In Document to Markdown, enable local OCR and select **Also OCR pages with a text layer**. This lets full-page recognition replace extracted text. The first run downloads language models and the document stays in your browser.
*   **Unmarked pages lost text too.** If the original yielded body text, keep the required masks and export again from the source with both flattening and image compression off. If the original also misses a term, try selecting it and check for scans, font encoding issues or split text runs.
*   **The reference is still visible despite a search miss.** Stop before sharing. Inspect every occurrence and the edges of each box. Keyword matching depends on existing text and may miss a duplicate inside an image. Empty extraction alone cannot certify a safe redaction.

## Test scope and sources

The December 23, 2026 local run used Node.js 24.21.0, PDF.js 6.4.299, pdf-lib 1.17.1 and a Node canvas adapter. It called the site’s two-page CC0 sample generator, keyword finder and PDF exporter directly, reopened all five results in memory and ran the checker via standard input.

The checker joins text runs in order and matches case exactly. These observations cover text extraction for this sample. The OCR advice comes from the converter code. The run did not test OCR results, browser downloads, encrypted files or metadata removal.

Studio uses pdf-lib’s [`copyPages`](https://pdf-lib.js.org/docs/api/classes/pdfdocument#copypages) for pages copied from the sample and [`drawImage`](https://pdf-lib.js.org/docs/api/classes/pdfpage#drawimage) for rendered images. The checker reads each page with PDF.js [`getTextContent`](https://mozilla.github.io/pdf.js/api/draft/module-pdfjsLib-PDFPageProxy.html#getTextContent).

AI assisted with experiment design, writing and running the checker, and drafting and editing both language editions. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[PDF Studio](https://sonictoollab.com/tools/pdf-studio)** — Merge, split, rotate, reorder, sign, compare and securely flatten redacted PDFs in your browser.
- **[Doc to Markdown](https://sonictoollab.com/tools/document-to-markdown)** — Extract PDF and Word content locally in your browser, then preview, edit, copy, and download the Markdown.

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/pdf-redaction-searchable-text). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
