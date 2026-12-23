---
title: "Browser OCR and Optional AI Processing"
canonical_url: "https://sonictoollab.com/articles/modern-ocr"
date_published: "2026-05-06"
date_modified: "2026-12-09"
category: "vision"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/ocr"
  - "https://sonictoollab.com/tools/image-compressor"
  - "https://sonictoollab.com/tools/pdf-converter"
---

# Browser OCR and Optional AI Processing

## Worked experiment: one synthetic receipt at two resolutions

These records come from actual runs on 2026-11-02. We created the synthetic samples and release them under CC0; they contain no real personal records. Download the same input, keep the settings, and compare your own output.

The clean image is 1000 × 660; the second is the same content downsampled to 240 × 158. Ground truth includes Notebook quantity 2 and amount 12.80, Pen quantity 1 and amount 3.50, and total 16.30. These numbers are demonstration text, not a payment record.

Local records use Tesseract.js 7.0.0 with eng and OEM 1 in a Node worker: the same recognition library as the tool, not a browser-UI timing test. Cloud records call this site’s real OCR endpoint with task extract and locale en; the response identifies gemini-3.8-flash. The cloud response was not mocked.

### ocr-clean.png

[![Synthetic OCR receipt explicitly marked not valid](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-clean.png)](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-clean.png)

Local engine confidence (not accuracy): 93. [Download local output](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-clean-local.txt) · [Download actual cloud response](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-clean-cloud.json)

#### Raw local text

```
SONICTOOLLAB DEMO

NOT A VALID RECEIPT
Date 2026-11-02

Item Qty Amount
Notebook 2 12.80
Pen 1 3.50
Subtotal 16.30
Tax 0.00
TOTAL 16.30
```

#### Raw cloud text

```
SONICTOOLLAB DEMO

NOT A VALID RECEIPT

Date 2026-11-02

Item        Qty   Amount

Notebook      2    12.80

Pen           1     3.50

Subtotal           16.30

Tax                 0.00

TOTAL              16.30
```

Cloud warnings (verbatim):

No warning in this response; this is not a correctness guarantee.

### ocr-small.png

[![Synthetic OCR receipt explicitly marked not valid](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-small.png)](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-small.png)

Local engine confidence (not accuracy): 16. [Download local output](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-small-local.txt) · [Download actual cloud response](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-small-cloud.json)

#### Raw local text

```
wer ary amt
```

#### Raw cloud text

```
SONICTOOLLAB DEMO

NOT A VALID RECEIPT

Date 2026-11-02

Item        Qty   Amount
Notebook      2    12.80
Pen           1     3.50

Subtotal           16.30
Tax                 0.00
TOTAL              16.30
```

Cloud warnings (verbatim):

*   Low-resolution pixelated bitmap font may cause character ambiguities.

<table><thead><tr><th>Checked field</th><th>Ground truth</th><th>Clean: local / cloud</th><th>Small: local / cloud</th></tr></thead><tbody><tr><td>Notebook</td><td>2 / 12.80</td><td>2 / 12.80 ✓</td><td>Missing / 2, 12.80</td></tr><tr><td>Pen</td><td>1 / 3.50</td><td>1 / 3.50 ✓</td><td>Missing / 1, 3.50</td></tr><tr><td>TOTAL</td><td>16.30</td><td>16.30 ✓</td><td>Missing / 16.30</td></tr></tbody></table>

The local small-image run returns only “wer ary amt” and loses the fields. Both clean-image outputs preserve the amounts, with different spaces and blank lines. The cloud run also reads these fields from the small image, but explicitly warns that the low-resolution pixelated font may cause ambiguities; this does not establish reliability on all low-resolution images. This sample does not cover Chinese, handwriting, rotation or occlusion, and cannot establish a general accuracy rate.

1.  Download the input and ground truth. In standard OCR mode select English; browser results can vary with the environment.
2.  If cloud processing is acceptable, switch to AI mode, select text extraction, and submit the same image once.
3.  Do not rely on confidence: check names, quantities, amounts and table reading order against the image.

[Download ground truth](https://sonictoollab.com/examples/editorial-2026-11-02/ocr-truth.txt)

[Download run provenance, byte counts and SHA-256 hashes](https://sonictoollab.com/examples/editorial-2026-11-02/results.json) · [License and reproduction notes](https://sonictoollab.com/examples/editorial-2026-11-02/README.txt)

Optical Character Recognition (OCR) has evolved from simple template matching to complex neural networks. Today, we have the choice between local, privacy-focused engines and cloud AI. The recorded experiment below compares one synthetic input at two resolutions.

## 1\. Local OCR: Tesseract.js and the Browser

In local mode, `Tesseract.js` runs recognition in a browser worker. The selected image is not sent to our server, although language data and library assets may need to be downloaded before recognition can run.

*   **Pros:** Image recognition runs on-device after required assets are available; no AI request is made.
*   **Cons:** Limited accuracy with complex layouts, handwriting, or low-resolution images.

## 2\. AI-Powered OCR: The New Standard

Multimodal models can combine visual recognition with language-based extraction and transformation. Our AI mode sends the image and selected task to a configured Gemini model through the server, so it should not be used for data that must remain on-device.

AI OCR can handle:

*   **Table Extraction:** Converting a screenshot of a spreadsheet into structured JSON or CSV.
*   **Handwriting:** Recognizing messy notes that traditional OCR would miss.
*   **Contextual Correction:** Automatically fixing typos based on the surrounding text.

## 3\. Our Hybrid Approach

In our [OCR Tool](https://sonictoollab.com/tools/ocr), we offer both modes. A user can start with the local engine for quick, private tasks and switch to "AI Enhancement" for difficult documents.

### Performance Tip

For local OCR, use a sharp, correctly oriented image with adequate contrast. This version passes the selected image to Tesseract.js and does not claim automatic grayscale or threshold preprocessing.

## 4\. Real-World Use Cases

From digitizing receipts for expense reports to extracting code snippets from video tutorials, OCR is an essential utility for modern workflows.

## 5\. Limits and a Verification Checklist

The current tool accepts JPEG, PNG, and WebP files up to 10MB. Standard mode can process multiple selected files and reports average Tesseract confidence; AI mode submits only the current image and may return language and quality warnings. Neither value guarantees correctness.

*   Correct orientation and crop unrelated borders before recognition.
*   Compare names, totals, dates, decimal separators, and code punctuation with the source.
*   For tables and multi-column pages, verify reading order as well as individual words.
*   Do not send credentials, identity documents, or regulated records to AI mode unless policy permits it.

## Build a test where character accuracy can still pass

Create a synthetic form with a left column containing invoice labels and a right column containing values. Use the rows `SUBTOTAL 31.15`, `TAX 2.49`, and `TOTAL 33.64`. Keep the amount strings the same in every version. Export one copy with a simple layout and another with two columns, a tighter line height, and a narrower gap. Run both files through the local workflow with the same language setting. The purpose is to test whether each label stays with its value even if all six tokens are individually recognized.

Store the expected rows as pairs. Check the original image beside each result and record both wrong characters and wrong row associations. A result with all six tokens but with the total attached to the tax label must fail. When comparing OCR engines, use the same image pixels and record which preprocessing was applied. For example, keep the original version alongside a copy cropped to the table. Enabling an image resize in one branch and leaving the other unchanged makes it difficult to attribute improvement to the recognizer itself.

## Decide between reviewing a row and rescanning a page

Use the case study's clean and degraded fixtures as a baseline before testing a real document. If the same glyph is mostly lost in every row, a fresh scan with better contrast is a better comparison than repeated attempts on the same degraded image. If individual characters look correct but the reading order is wrong, crop the table or each column and confirm associations against the original layout. Record edited values separately so the final output can be traced back to the page.

For a document with many pages, manually review the pages containing totals, signatures, dates, and multi-column tables first. Samples selected only from the first page often miss layout changes later in the document. If you must send a crop to a hosted service, use a public fixture for the reproducibility record and follow your organization's policy for the original. Engine comparisons made on these fixtures describe the exact inputs and settings; they do not guarantee the same accuracy on handwriting, invoices with rotated text, or a different language.

## Conclusion

Choose local mode when on-device processing is required, and AI mode only when cloud processing is acceptable. Accuracy varies by language, image quality, layout, handwriting, and model behavior, so important results should be reviewed manually.

## Implementation References

*   [Tesseract.js Documentation](https://github.com/naptha/tesseract.js)
*   [Site Privacy Policy and AI Data Handling](https://sonictoollab.com/privacy)

---

## Try the Online Tools Mentioned in This Guide

- **[OCR Text Recognition](https://sonictoollab.com/tools/ocr)** — Extract text from images with AI-enhanced accuracy
- **[Image Compressor](https://sonictoollab.com/tools/image-compressor)** — Compress JPEG, PNG and WebP images locally
- **[PDF Converter](https://sonictoollab.com/tools/pdf-converter)** — Convert PDF to images (JPG, PNG) or merge multiple images into one PDF

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/modern-ocr). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
