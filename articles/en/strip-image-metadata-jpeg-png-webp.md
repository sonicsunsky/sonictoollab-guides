---
title: "Strip JPEG, PNG, and WebP Metadata Safely"
canonical_url: "https://sonictoollab.com/articles/strip-image-metadata-jpeg-png-webp"
date_published: "2026-12-30"
date_modified: "2026-12-30"
category: "security"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/privacy-studio"
  - "https://sonictoollab.com/tools/image-compressor"
  - "https://sonictoollab.com/tools/image-converter"
---

# Strip JPEG, PNG, and WebP Metadata Safely

Re-encoding a photo on an HTML Canvas strips most EXIF tags, but it alters original pixel compression and can bloat files. Stripping metadata directly at the binary container level keeps pixels untouched—yet skipping JPEG post-SOS segments and EOI trailers, PNG ancillary chunks after `IEND`, or WebP `VP8X` header flags and odd-byte RIFF padding leaves hidden data or malformed lengths behind. Here is a reproducible local check against SonicToolLab’s lossless metadata cleaner across all three formats.

## What container-level stripping removes and keeps

In SonicToolLab’s [Privacy Redactor & Metadata Cleaner](https://sonictoollab.com/tools/privacy-studio) (`app/utils/studio-image-metadata.ts`), `cleanImageMetadata` copies allowlisted segments or chunks directly from raw bytes without decoding or re-encoding pixels:

*   **JPEG:** drops `APP1` (EXIF and XMP), `APP13` (IPTC), `COM` (`0xFFFE`), and non-allowlisted `APPn` markers; truncates embedded thumbnails past byte 16 of `APP0 JFIF` and zeroes thumbnail dimensions; keeps `APP2 ICC_PROFILE\0` and `APP14 Adobe`; continues past `0xFFDA` (SOS) scans to strip metadata placed between scans, and stops at `0xFFD9` (EOI) to drop trailing bytes.
*   **PNG:** keeps only `IHDR`, `PLTE`, `IDAT`, `IEND`, `tRNS`, `iCCP`, `sRGB`, `gAMA`, `cHRM`, `pHYs`, `sBIT`, `bKGD`, APNG chunks (`acTL`/`fcTL`/`fdAT`), and HDR color chunks (`cICP`/`mDCV`/`cLLI`). Drops `eXIf`, `tEXt`, `zTXt`, `iTXt`, `tIME`, and unknown ancillary chunks, stopping immediately after `IEND`.
*   **WebP (RIFF):** keeps `VP8` , `VP8L`, `VP8X`, `ALPH`, `ICCP`, `ANIM`, and `ANMF`; strips `EXIF`, `XMP` , and other non-allowlisted chunks while stepping past `size + (size % 2)` RIFF padding; clears bits `0x0c` (EXIF `0x08` and XMP `0x04`) in the `VP8X` flag byte; and rewrites the 4-byte little-endian RIFF payload length.

## Replay locally with synthetic JPEG, PNG, and WebP fixtures

Save the script below as `check-metadata.ts` and run `./node_modules/.bin/jiti check-metadata.ts` from the repository root to call `app/utils/studio-image-metadata.ts` directly. Each synthetic fixture injects a fake camera make (`TestCam`), `Orientation=6`, sample GPS coordinates (`31.2304, 121.4737`), a color profile marker, and container edge cases (JFIF thumbnail, post-SOS XMP, EOI/IEND trailers, an unknown PNG ancillary chunk, and odd-length WebP `EXIF`/`XMP` chunks).

```
// Save as check-metadata.ts in the repository root and run:
// ./node_modules/.bin/jiti check-metadata.ts
import { cleanImageMetadata } from "./app/utils/studio-image-metadata.ts";
import { crc32 } from "node:zlib";
import { createHash } from "node:crypto";

const sha12 = (b: Uint8Array) => createHash("sha256").update(b).digest("hex").slice(0, 12);
const u16be = (n: number) => Buffer.from([(n >> 8) & 0xff, n & 0xff]);
const u32le = (n: number) => { const b = Buffer.alloc(4); b.writeUInt32LE(n >>> 0, 0); return b; };
const jpegSeg = (m: number, p: Buffer) => Buffer.concat([Buffer.from([0xff, m]), u16be(p.length + 2), p]);
const riffChunk = (id: string, p: Buffer) =>
  Buffer.concat([Buffer.from(id, "ascii"), u32le(p.length), p, p.length % 2 ? Buffer.from([0]) : Buffer.alloc(0)]);

function buildExifApp1() {
  const tiff = Buffer.alloc(160);
  tiff.write("II", 0, "ascii"); tiff.writeUInt16LE(42, 2); tiff.writeUInt32LE(8, 4);
  tiff.writeUInt16LE(3, 8);
  tiff.writeUInt16LE(271, 10); tiff.writeUInt16LE(2, 12); tiff.writeUInt32LE(8, 14); tiff.writeUInt32LE(50, 18);
  tiff.writeUInt16LE(274, 22); tiff.writeUInt16LE(3, 24); tiff.writeUInt32LE(1, 26); tiff.writeUInt16LE(6, 30);
  tiff.writeUInt16LE(34853, 34); tiff.writeUInt16LE(4, 36); tiff.writeUInt32LE(1, 38); tiff.writeUInt32LE(58, 42);
  tiff.write("TestCam\0", 50, "ascii");
  tiff.writeUInt16LE(4, 58);
  tiff.writeUInt16LE(1, 60); tiff.writeUInt16LE(2, 62); tiff.writeUInt32LE(2, 64); tiff.write("N\0", 68, "ascii");
  tiff.writeUInt16LE(2, 72); tiff.writeUInt16LE(5, 74); tiff.writeUInt32LE(3, 76); tiff.writeUInt32LE(112, 80);
  tiff.writeUInt16LE(3, 84); tiff.writeUInt16LE(2, 86); tiff.writeUInt32LE(2, 88); tiff.write("E\0", 92, "ascii");
  tiff.writeUInt16LE(4, 96); tiff.writeUInt16LE(5, 98); tiff.writeUInt32LE(3, 100); tiff.writeUInt32LE(136, 104);
  const rat = (off: number, num: number, den: number) => { tiff.writeUInt32LE(num, off); tiff.writeUInt32LE(den, off + 4); };
  rat(112, 31, 1); rat(120, 13, 1); rat(128, 4944, 100);
  rat(136, 121, 1); rat(144, 28, 1); rat(152, 2532, 100);
  return Buffer.concat([Buffer.from("Exif\0\0", "ascii"), tiff]);
}

function pngChunk(type: string, data: Buffer) {
  const b = Buffer.alloc(data.length + 12);
  b.writeUInt32BE(data.length, 0); b.write(type, 4, 4, "ascii"); data.copy(b, 8);
  b.writeUInt32BE(crc32(b.subarray(4, -4)), b.length - 4);
  return b;
}

// 1) JPEG with JFIF thumbnail, EXIF, ICC, IPTC, COM, SOS, post-SOS XMP, EOI trailer
const app0 = jpegSeg(0xe0, Buffer.concat([Buffer.from("JFIF\0\x01\x02\x01\x00\x48\x00\x48\x02\x02", "latin1"), Buffer.alloc(12, 0xaa)]));
const sos = Buffer.from([0xff,0xda,0x00,0x08,0x01,0x01,0x00,0x00,0x3f,0x00,0x12,0x34,0xff,0x00,0x56,0xff,0xd0,0x78]);
const jpegIn = Buffer.concat([
  Buffer.from([0xff, 0xd8]), app0, jpegSeg(0xe1, buildExifApp1()),
  jpegSeg(0xe2, Buffer.concat([Buffer.from("ICC_PROFILE\0", "ascii"), Buffer.from([1, 1, 0x10, 0x20])])),
  jpegSeg(0xed, Buffer.from("Photoshop 3.0\0IPTC-SECRET", "ascii")),
  jpegSeg(0xfe, Buffer.from("editor-note", "ascii")), sos,
  jpegSeg(0xe1, Buffer.from("http://ns.adobe.com/xap/1.0/\0<x:xmpmeta>secret</x:xmpmeta>", "ascii")),
  Buffer.from([0xff, 0xd9]), Buffer.from("TRAILING_SECRET", "ascii"),
]);

// 2) PNG with iCCP, eXIf, tEXt, iTXt, tIME, unknown abCd, IDAT, IEND, trailer
const ihdr = Buffer.alloc(13); ihdr.writeUInt32BE(1, 0); ihdr.writeUInt32BE(1, 4); ihdr[8] = 8; ihdr[9] = 6;
const idat = Buffer.from([0x78,0x9c,0x63,0x60,0x60,0x60,0xf8,0x0f,0x00,0x01,0x04,0x01,0x00]);
const pngIn = Buffer.concat([
  Buffer.from("89504e470d0a1a0a", "hex"), pngChunk("IHDR", ihdr),
  pngChunk("iCCP", Buffer.concat([Buffer.from("sRGB\0\0", "ascii"), Buffer.from([1, 2])])),
  pngChunk("eXIf", buildExifApp1().subarray(6)), pngChunk("tEXt", Buffer.from("Author\0SecretName", "latin1")),
  pngChunk("iTXt", Buffer.from("XML:com.adobe.xmp\0\0\0\0\0<xmp/>", "utf8")),
  pngChunk("tIME", Buffer.from([0x07,0xea,0x0c,0x1e,0x02,0x00,0x00])),
  pngChunk("abCd", Buffer.from("priv-data", "ascii")), pngChunk("IDAT", idat),
  pngChunk("IEND", Buffer.alloc(0)), Buffer.from("AFTER_IEND", "ascii"),
]);

// 3) WebP with VP8X (0x2c = ICCP|EXIF|XMP), ICCP, VP8L, odd-len EXIF (161B), odd-len XMP (25B)
const vp8x = Buffer.alloc(10); vp8x[0] = 0x20 | 0x08 | 0x04;
const vp8l = Buffer.from([0x2f,0x00,0x00,0x00,0x00,0x07,0x10,0x11,0x11,0x88,0x88,0xfe,0x07,0x00]);
const exifOdd = Buffer.concat([buildExifApp1().subarray(6), Buffer.from([0x21])]);
const webpBody = Buffer.concat([
  Buffer.from("WEBP", "ascii"), riffChunk("VP8X", vp8x), riffChunk("ICCP", Buffer.from("ICCPDATA", "ascii")),
  riffChunk("VP8L", vp8l), riffChunk("EXIF", exifOdd),
  riffChunk("XMP ", Buffer.from("<x:xmpmeta>hi</x:xmpmeta>", "ascii")),
]);
const webpIn = Buffer.concat([Buffer.from("RIFF", "ascii"), u32le(webpBody.length), webpBody]);

for (const [name, buf] of [["JPEG", jpegIn], ["PNG", pngIn], ["WebP", webpIn]] as const) {
  const res = cleanImageMetadata(buf.buffer.slice(buf.byteOffset, buf.byteOffset + buf.byteLength));
  const out = Buffer.from(await res.blob.arrayBuffer());
  console.log(name, buf.length, "→", out.length, sha12(buf), "→", sha12(out), "removed=", res.removed);
}
```

## Measured output and chunk-by-chunk checks

Executed on 2026-12-30 (UTC) on Linux with Node.js `v24.24.0` via `jiti`. Measured summary from the full fixture verification run:

```
JPEG: inputBytes=363 outputBytes=60 sha12_in=7d55f6c53a3c sha12_out=a5d90f59fff2
  removed=["JFIF thumbnail","EXIF / XMP","IPTC","JPEG metadata","EXIF / XMP"]
  markers_out=["FFE0(14B)","FFE2(16B)","SOS(18B)","EOI"] trailingBytes=0
  out_has_sos_exact=true out_has_icc=true out_jfif_thumb_dims=[0,0]
  out_has_exif=false out_has_xmp=false out_has_iptc=false out_has_comment=false out_has_trailer=false

PNG: inputBytes=381 outputBytes=90 sha12_in=a791252a7489 sha12_out=d94e66fcd358
  removed=["eXIf","tEXt","iTXt","tIME","abCd"]
  chunks_out=["IHDR(13B)","iCCP(8B)","IDAT(13B)","IEND(0B)"] trailingBytes=0
  out_has_idat_exact=true out_has_iccp=true out_has_after_iend=false

WebP: inputBytes=272 outputBytes=68 sha12_in=25c0670eba2c sha12_out=a6580aa4e174
  removed=["EXIF","XMP"]
  chunks_out=["VP8X(10B)","ICCP(8B)","VP8L(14B)"] riffSize=60 actualBody=60 vp8xFlagsHex=0x20
  out_has_vp8l_exact=true out_has_iccp_exact=true out_has_exif=false out_has_xmp=false

Multi-scan JPEG: in=49 out=34 removed=["JPEG metadata"]
  markers_out=["SOS(18B)","SOS(12B)","EOI"] trailingBytes=0 has_sos2=true has_com=false
```

<table><thead><tr><th scope="col">Synthetic fixture</th><th scope="col">Input → output bytes</th><th scope="col">Removed metadata</th><th scope="col">Retained invariants</th></tr></thead><tbody><tr><th scope="row">JPEG</th><td>363 → 60 B</td><td>JFIF thumb, APP1 EXIF, APP13 IPTC, COM, post-SOS XMP, 15 B EOI trailer</td><td><code>APP0(14B, [0,0])</code>, <code>APP2 ICC_PROFILE</code>, exact <code>SOS</code></td></tr><tr><th scope="row">PNG</th><td>381 → 90 B</td><td><code>eXIf</code>, <code>tEXt</code>, <code>iTXt</code>, <code>tIME</code>, <code>abCd</code>, 10 B IEND trailer</td><td><code>IHDR</code>, <code>iCCP</code>, exact <code>IDAT</code>, <code>IEND</code></td></tr><tr><th scope="row">WebP</th><td>272 → 68 B</td><td><code>EXIF</code> (161 B + 1 B pad), <code>XMP </code>(25 B + 1 B pad)</td><td><code>VP8X 0x2c → 0x20</code>, <code>RIFF 264 → 60</code>, exact <code>ICCP</code> &amp; <code>VP8L</code></td></tr><tr><th scope="row">Multi-scan JPEG</th><td>49 → 34 B</td><td>COM between two SOS scans</td><td><code>SOS(18B)</code>, <code>SOS(12B)</code>, <code>EOI</code></td></tr></tbody></table>

## Three real-world traps to check

1.  **Dropping EXIF Orientation rotates portrait photos sideways:** both the JPEG and PNG fixtures reported `Orientation: 6` in `details`, yet lossless stripping removes `APP1` / `eXIf` while keeping `SOS` and `IDAT` bytes verbatim. If a photo relies on Orientation=6 for display, bake the rotation into pixels first. See [Browser Image Validation: Magic Bytes, EXIF, and Pixel Caps](https://sonictoollab.com/articles/image-validation-exif-security) for orientation alignment checks.
2.  **Removing WebP chunks without updating `VP8X` flags or RIFF size:** stripping `EXIF` and `XMP` while leaving `VP8X` at `0x2c` (instead of `0x20`), or forgetting the 1-byte RIFF pad after odd-length chunks (161 B and 25 B in this run), breaks downstream RIFF parsers.
3.  **An empty `details` list does not prove metadata is absent:** `readExif` only decodes TIFF-headed EXIF (`II`/`MM` + `42`), so the post-SOS XMP `APP1` segment did not appear in `details`—even though the `marker === 0xe1` branch still removed it (hence two `"EXIF / XMP"` entries in `removed`). Verify the output container’s markers or chunks rather than trusting summary fields alone.

## Scope, specifications, and AI disclosure

All measurements run on minimal synthetic binary fixtures calling `cleanImageMetadata` directly in Node.js `v24.24.0`. They verify container framing, chunk removal, and byte preservation—not vendor-specific MakerNote layouts, full pixel decoding, or browser rendering. To verify recompressed PNG scanlines instead, see [How to Verify Lossless PNG Compression](https://sonictoollab.com/articles/verify-lossless-png-compression).

*   [CIPA DC-008 EXIF specification](https://www.cipa.jp/std/documents/download_e.html?DC-008-Translation-2023-E)
*   [W3C PNG Third Edition (chunks, eXIf, tEXt, iTXt)](https://www.w3.org/TR/2025/REC-png-3-20250624/)
*   [Google WebP RIFF container specification (VP8X flags and padding)](https://developers.google.com/speed/webp/docs/riff_container)

AI assisted with synthetic fixture design, writing and running the local verification scripts, and drafting and editing both editions. This article has not been human-reviewed. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[Privacy Redactor & Metadata Cleaner](https://sonictoollab.com/tools/privacy-studio)** — Mask text and images locally, remove common photo and PDF metadata, and clean tracking links.
- **[Image Compressor](https://sonictoollab.com/tools/image-compressor)** — Compress JPEG, PNG and WebP images locally
- **[Image Converter](https://sonictoollab.com/tools/image-converter)** — Convert images between JPEG, PNG and WebP locally

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/strip-image-metadata-jpeg-png-webp). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
