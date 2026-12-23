---
title: "Privacy Architecture for Online Tools"
canonical_url: "https://sonictoollab.com/articles/data-privacy"
date_published: "2026-05-06"
date_modified: "2026-12-09"
category: "security"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/ocr"
  - "https://sonictoollab.com/tools/pdf-converter"
  - "https://sonictoollab.com/tools/ai-image-editor"
---

# Privacy Architecture for Online Tools

“Runs in a browser” and “stays on your device” are not the same claim. This audit separates local transformations, server APIs, infrastructure telemetry, and advertising so users can decide what data is appropriate for each tool.

## 1\. The Problem with Cloud-Only Tools

Many online tools require you to upload your files or text to a server. This creates several risks:

*   **Data Persistence:** How long is your data stored on their disks?
*   **Third-Party Access:** Who else has access to those servers?
*   **Privacy Policy Loopholes:** Is your "anonymous" data being used to train AI models?

## 2\. The Solution: Local Browser Processing

The [Base64 Converter](https://sonictoollab.com/tools/base64) uses browser encoding APIs and the [JSON Formatter](https://sonictoollab.com/tools/json-formatter) uses `JSON.parse`/`JSON.stringify`. Image compression, coordinate conversion, and standard Tesseract OCR also process the selected input in browser code. These actions do not post the payload to a SonicToolLab API.

This approach offers:

*   **No payload upload:** The transformation starts after the page code and any required model assets have loaded.
*   **Reduced Exposure:** Keeping input in the browser avoids creating an additional server-side copy, although users should still keep their browser and device secure.
*   **Clearer failure boundary:** a transformation can still fail because of browser memory, file limits, or unsupported formats; local does not mean unlimited.

## 3\. Transparency in AI Usage

When AI is required (for example, Regex explanation, AI OCR, or [AI photo editing](https://sonictoollab.com/tools/ai-image-editor)), the tool is labeled accordingly. The submitted text or image is sent over HTTPS through our server to the configured AI provider, whose processing and retention terms also apply. Do not submit secrets or regulated data to an AI mode.

## 4\. Processing Matrix for This Tool Site

*   **Local browser:** JSON formatting, Base64, coordinate conversion, image compression, and standard OCR transform input on the device.
*   **Browser network:** currency, weather, and IP features request external or server data; the query and ordinary request metadata cross a network boundary. The Location tool reads browser geolocation and handles the coordinates locally on its page.
*   **Cloud AI:** AI-labelled generation, explanation, translation, or editing sends the submitted payload through a SonicToolLab API to the configured model provider.
*   **Advertising:** AdSense is limited by an explicit route allowlist to manually reviewed editorial articles. Every interactive tool—including content-rich tools—remains ad-free, and authentication, payment, chat, Builder, hubs, legal pages, noindex pages, and 404s are also excluded.

## 5\. A Data-Flow Checklist

1.  Check whether the action is marked local or AI before adding real input.
2.  Open browser DevTools Network and run a harmless sample; local transforms should not upload that payload.
3.  Remove API keys, access tokens, customer records, and document metadata even when using a local tool.
4.  Remember that hosting, security, and ad providers may receive ordinary request data such as IP address and user agent when a page loads.
5.  Use the Google consent message to manage advertising choices where it applies; ads are restricted to manually reviewed editorial article pages.

Consent configuration is partly an account-side control: the site exposes Google's privacy-options hook and a privacy-policy fallback, while the certified CMP message for the EEA, UK, and Switzerland must be active in AdSense Privacy & messaging. A page-level link cannot substitute for that account configuration.

### 🔒 Privacy Promise

We prefer local processing when it is practical and label tools that require browser-network or AI processing so you can make an informed choice.

## Use a synthetic marker to check actual data movement

Make a small test file named `local-flow-fixture.txt` containing a synthetic identifier such as `FLOW-TEST-042`. Use an ordinary browser profile with extensions disabled, open the page, and let its initial requests finish. Open the Network panel, turn on Preserve log, and clear the recorded entries. Run one operation with the test file. Inspect fetch and XHR entries around the action, but keep the full log visible as well. A request may send data as a form submission, a beacon, a WebSocket message, or an image request instead of fetch. Check the destination, method, content type, and request initiator where available.

Distinguish application downloads from document uploads. A local OCR tool may download its worker and language data from a server. Those transfers say something about what the browser needs to run, while requests containing a document body say where the document goes. Compare a first run in a fresh profile with a second run after dependencies are cached. If a marker is missing from the network log, that is only evidence for the observed run. Compression, encryption, or binary framing can hide a marker from a simple text search. It is still worth checking request sizes and following the application path around any unexplained request.

## Repeat with the network disabled and inspect the export

Switch the browser's Network panel to Offline once the page and its required runtime assets are loaded. Run the saved fixture again and record whether the conversion and download complete. In a fresh session, repeat before worker assets have loaded. Compare the outcomes instead of calling both tests a blanket offline guarantee. For a tool that calls an online model, use a synthetic request in a separate session and inspect what is handed off after you explicitly choose that feature.

The converted artifact is another boundary. Export a file from the synthetic run and check its metadata and properties independently. An image conversion may preserve location metadata, and a document can contain author properties, annotations, or comments even when the visible page looks clean. Compare the real file format with your team's handling rules before sharing it. Write down which operations and browser versions you inspected, so that a later product update can trigger a targeted recheck.

## 6\. Conclusion

Privacy shouldn't be a premium feature; it should be the default. By choosing local-first tools, you protect your intellectual property and personal data without sacrificing efficiency.

## Policy and Technical References

*   [Google AdSense — CMP requirements](https://support.google.com/adsense/answer/13554116)
*   [MDN — Fetch API and network requests](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)

## Observe one local operation without uploading private data

Encode a harmless, distinctive marker and inspect requests during that operation. The recorded observation separates payload transmission from ordinary page requests; analytics and advertising were intercepted during verification.

Recorded: 2026-11-13 · Public synthetic inputs created by this site, not real customer records. Download the actual inputs and outputs to repeat the task.

### Repeat the task and compare the result

1.  Wait for Base64 to load, open DevTools Network and clear the request list.
2.  Enter PUBLIC\_PRIVACY\_PROBE\_20261113 and choose Encode. Inspect request URLs and payloads for the marker and its Base64 representation.
3.  Compare privacy-observation.json, then repeat after an update. Do not use a real secret as a probe.

Public test marker

`PUBLIC_PRIVACY_PROBE_20261113`

Post-operation observation window

800 ms

Observed requests

0

Raw or Base64 marker found in requests

No

Page loading still requests scripts and styles, and infrastructure can observe ordinary connection metadata. That is a separate question from uploading this input.

### What this observation establishes, and its limits

An 800ms observation of one operation cannot certify every route, extension, future version or provider. AI modes have a separate network boundary. No observed marker transmission is narrower than “this website never sends data”.

### Download the exact input and output

*   [privacy-observation.json](https://sonictoollab.com/examples/publisher-2026-11-13/privacy-observation.json)

[Run provenance and SHA-256 hashes](https://sonictoollab.com/examples/publisher-2026-11-13/results.json) · [CC0 license and scope](https://sonictoollab.com/examples/publisher-2026-11-13/README.txt) · [Download all files and the offline verifier](https://sonictoollab.com/examples/publisher-2026-11-13/publisher-examples.zip)

Unzip into one folder and run node verify.mjs with Node installed to check file hashes, encoding, number behavior and demo signatures. Use the steps above for Word layout and browser interaction.

[Open tool: base64](https://sonictoollab.com/tools/base64)

[Chrome DevTools: inspect network activity](https://developer.chrome.com/docs/devtools/network/)

[Different result or an error? Contact the author with steps and a non-sensitive sample.](https://sonictoollab.com/contact)

---

## Try the Online Tools Mentioned in This Guide

- **[OCR Text Recognition](https://sonictoollab.com/tools/ocr)** — Extract text from images with AI-enhanced accuracy
- **[PDF Converter](https://sonictoollab.com/tools/pdf-converter)** — Convert PDF to images (JPG, PNG) or merge multiple images into one PDF
- **[AI Image Editor](https://sonictoollab.com/tools/ai-image-editor)** — Edit images with natural-language prompts, continue refining results, erase objects, adjust aspect ratio, preview, and download.

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/data-privacy). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
