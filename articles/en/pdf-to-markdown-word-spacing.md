---
title: "Debug PDF to Markdown Spacing and Line Breaks"
canonical_url: "https://sonictoollab.com/articles/pdf-to-markdown-word-spacing"
date_published: "2026-12-23"
date_modified: "2026-12-23"
category: "productivity"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/document-to-markdown"
---

# Debug PDF to Markdown Spacing and Line Breaks

A label reads “Lot 42” in a PDF, but searching the Markdown for that phrase finds nothing. Search for `Lot` and `42` separately. If both survive, open the raw Markdown and check whether a space, a newline or nothing separates them.

## Locate the change in the separator

1.  Choose a selectable horizontal line. Note the page and neighboring fields. Paste the line into a plain-text editor with whitespace visible. Treat this as a comparison because the viewer can infer spaces during copying too.
2.  Convert the same file with [Document to Markdown](https://sonictoollab.com/tools/document-to-markdown). Compare the source with the preview in this tool. A single newline within a paragraph renders as a visible line break here, so Lot and 42 separated by a newline appear on separate lines. Other Markdown viewers may display that newline as a space. Check the raw source to identify the actual separator.
3.  If you can debug the converter, inspect `content.items` just before `pdfTextToLines`. If one `str` already contains `Lot42`, a rule for gaps between items has nowhere to insert a space. For two items, check the numbers below.

## Measure from the end of the first fragment

In this left-to-right fixture, Lot starts at x = 10 and spans 30 units, so it ends at 40. If 42 starts at 43, the gap is only 3. Subtracting the two starting positions gives 33 and counts the width of Lot as whitespace.

The second fragment has height 25. The tool first checks for a line ending on the previous item or a vertical displacement greater than 11.25 (25 × 0.45). On the same line, a gap must strictly exceed 3 (25 × 0.12) to add a space. The code below also shows the minimum thresholds. These rules belong to this converter. Other extractors can disagree.

## Replay five boundary cases

Paste the whole block into a blank page’s developer console or a Node.js REPL. This reduced example handles two nonempty fragments with no surrounding whitespace or Markdown characters to escape. It prints the gap, vertical shift, first item’s line-ending flag and a JSON string.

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

## Observed output and repair choices

On December 21, 2026, the site’s `pdfTextToLines` function and the reduced example ran separately in Node.js 24.21.0. All five outputs matched. The JSON notation `\n` represents one actual newline.

```
3 0 false "Lot42"
4 0 false "Lot 42"
4 11 false "Lot 42"
4 12 false "Lot\n42"
3 0 true "Lot\n42"
```

*   **The first two rows differ by one unit.** Check the field definition. Insert a space here if Lot labels the value 42. Splitting a literal identifier Lot42 would break exact matching.
*   **Rows three and four have the same gap.** Join the fragments only after checking that 42 belongs on the same row in the original. Preserve a genuine record boundary. Replacing newlines globally can fuse adjacent records.
*   **The last row repeats the first row’s positions.** The first item’s line-ending flag alone forces a break. Tuning the space threshold cannot fix this case. After editing, search for the whole field and check that the next record still stands alone.

## Test scope and sources

The test supplied synthetic items directly. It did not parse a PDF or test browser conversion, OCR, rotated text or column order. If no text on the page is selectable, check for an image-only scan first. See the [OCR guide](https://sonictoollab.com/articles/modern-ocr).

For the item fields, see [PDF.js TextItem](https://mozilla.github.io/pdf.js/api/draft/module-pdfjsLib.html#~TextItem). This run checked the pdfjs-dist 6.4.299 declarations and the converter in `app/utils/pdf-to-markdown.ts`.

AI assisted with test design, example code, drafting and editing both editions. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[Doc to Markdown](https://sonictoollab.com/tools/document-to-markdown)** — Extract PDF and Word content locally in your browser, then preview, edit, copy, and download the Markdown.

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/pdf-to-markdown-word-spacing). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
