---
title: "How to Verify Lossless PNG Compression"
canonical_url: "https://sonictoollab.com/articles/verify-lossless-png-compression"
date_published: "2026-12-16"
date_modified: "2026-12-16"
category: "vision"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/image-compressor"
---

# How to Verify Lossless PNG Compression

Key takeaway: Strict lossless shrinks PNG IDAT payloads while preserving 16-bit color, transparent-pixel RGB, and non-IDAT chunks verbatim

Try the public sample PNG locally in your browser (2,995 B → 998 B, zero uploads), then verify the bytes with the script below.

[Open Lossless PNG Compressor](https://sonictoollab.com/tools/image-compressor)

A smaller PNG can preserve 16-bit color, RGB values in fully transparent pixels, and text comments. Check that by comparing the inflated image data and the rest of the chunks separately with a local script.

## Compare the bytes after inflating IDAT

The payloads of a PNG’s IDAT chunks form a single zlib stream when joined in order. A chunk boundary can fall anywhere in that stream. Strict lossless mode inflates and recompresses the stream, preserves the other chunks verbatim, and keeps the original if the candidate is no smaller. Recompression can change the file hash. Comparing the inflated scanlines, including their filter bytes, and the remaining chunks checks what this path preserves.

## Generate fixtures and compress once

1.  Save the script below as `check-png.mjs` and use Node.js 24 to run the first command in an empty folder. It generates three static 64 × 32 PNGs with 16 bits per channel.
2.  Select **Strict lossless** in the [Image Compressor](https://sonictoollab.com/tools/image-compressor), add `source.png`, and save the download as `source-compressed.png`. Use that name even if the tool keeps the original.
3.  Run the remaining commands in the same folder to check the compressed result, the change to transparent RGB, and the missing text chunk. The script reads the files locally and prints the comparisons.

```
node check-png.mjs --fixtures
node check-png.mjs source.png source-compressed.png
node check-png.mjs source.png changed-transparent-rgb.png
node check-png.mjs source.png without-text.png
```

Show check-png.mjs

```
import { readFileSync, writeFileSync } from 'node:fs'
import { crc32, deflateSync, inflateSync } from 'node:zlib'

const signature = Buffer.from('89504e470d0a1a0a', 'hex')

function chunk(type, data) {
  const bytes = Buffer.alloc(data.length + 12)
  bytes.writeUInt32BE(data.length)
  bytes.write(type, 4, 4, 'ascii')
  data.copy(bytes, 8)
  bytes.writeUInt32BE(crc32(bytes.subarray(4, -4)), bytes.length - 4)
  return bytes
}

function fixture({ red = 41, text = true } = {}) {
  const width = 64
  const height = 32
  const header = Buffer.alloc(13)
  header.writeUInt32BE(width)
  header.writeUInt32BE(height, 4)
  header[8] = 16
  header[9] = 6

  const stride = 1 + 8 * width
  const scanlines = Buffer.alloc(stride * height)
  for (let y = 0; y < height; y++) {
    for (let x = 0; x < width; x++) {
      const pixel = y * stride + 1 + x * 8
      scanlines.writeUInt16BE(x === 0 ? red : 40000, pixel)
      scanlines.writeUInt16BE(12345, pixel + 2)
      scanlines.writeUInt16BE(23456, pixel + 4)
      scanlines.writeUInt16BE(x === 0 ? 0 : 32768, pixel + 6)
    }
  }

  const stream = deflateSync(scanlines, { level: 0 })
  return Buffer.concat([
    signature,
    chunk('IHDR', header),
    ...(text ? [chunk('tEXt', Buffer.from('Comment\0Synthetic fixture'))] : []),
    chunk('IDAT', stream.subarray(0, 7)),
    chunk('IDAT', stream.subarray(7)),
    chunk('IEND', Buffer.alloc(0)),
  ])
}

function pngParts(file) {
  if (!file.subarray(0, 8).equals(signature)) throw new Error('Expected PNG')
  const data = []
  const other = []
  for (let pos = 8; pos + 12 <= file.length;) {
    const end = pos + 12 + file.readUInt32BE(pos)
    if (end > file.length) throw new Error('Truncated chunk')
    const type = file.toString('ascii', pos + 4, pos + 8)
    if (crc32(file.subarray(pos + 4, end - 4)) !== file.readUInt32BE(end - 4)) {
      throw new Error('Chunk CRC mismatch')
    }
    if (['acTL', 'fcTL', 'fdAT'].includes(type)) throw new Error('Expected static PNG')
    if (type === 'IDAT') data.push(file.subarray(pos + 8, end - 4))
    else other.push(file.subarray(pos, end))
    if (type === 'IEND' && end === file.length && data.length) {
      return {
        filtered: inflateSync(Buffer.concat(data), { maxOutputLength: 64 * 1024 * 1024 }),
        other,
        idatCount: data.length,
      }
    }
    pos = end
  }
  throw new Error('Incomplete PNG')
}

function compare(before, after) {
  const a = pngParts(before)
  const b = pngParts(after)
  return {
    fileBytes: [before.length, after.length],
    idatChunks: [a.idatCount, b.idatCount],
    sameFile: before.equals(after),
    sameFilteredBytes: a.filtered.equals(b.filtered),
    sameOtherChunks: a.other.length === b.other.length &&
      a.other.every((bytes, i) => bytes.equals(b.other[i])),
  }
}

const args = process.argv.slice(2)
if (args.length === 1 && args[0] === '--fixtures') {
  writeFileSync('source.png', fixture(), { flag: 'wx' })
  writeFileSync('changed-transparent-rgb.png', fixture({ red: 42 }), { flag: 'wx' })
  writeFileSync('without-text.png', fixture({ text: false }), { flag: 'wx' })
} else if (args.length === 2) {
  const [before, after] = args.map(path => readFileSync(path))
  console.log(JSON.stringify(compare(before, after), null, 2))
} else {
  throw new Error('Usage: node check-png.mjs --fixtures | before.png after.png')
}
```

## Distinguish recompression, sample changes, and metadata loss

On December 16, 2026, the example ran in Node.js 24.21.0 and the site’s strict lossless engine ran directly in the same process. Every row compares with source.png. The source uses zlib level zero to leave room for recompression. The byte counts are specific to this synthetic fixture.

<table><thead><tr><th scope="col">Compared file</th><th scope="col">File bytes</th><th scope="col">IDAT chunks</th><th scope="col"><code>sameFile</code></th><th scope="col"><code>sameFilteredBytes</code></th><th scope="col"><code>sameOtherChunks</code></th></tr></thead><tbody><tr><th scope="row"><code>source.png</code></th><td>16533</td><td>2</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>source-compressed.png</code></th><td>212</td><td>1</td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>changed-transparent-rgb.png</code></th><td>16533</td><td>2</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>without-text.png</code></th><td>16496</td><td>2</td><td><code>false</code></td><td><code>true</code></td><td><code>false</code></td></tr></tbody></table>

*   **Strict lossless output.** Two IDAT chunks became one, and both the scanlines and non-IDAT chunks matched byte for byte. Running that output through the same engine again returned the same 212 bytes.
*   **Changed color samples.** The red sample in each fully transparent pixel of the leftmost column changed from 41 to 42. The column remains invisible under normal alpha compositing, but the scanline check caught the change. The file size also stayed the same.
*   **Missing text chunk.** Removing the tEXt chunk containing the synthetic comment left the scanlines intact and failed the other-chunks check. A pixel comparison would miss this change.

## Choose the check that matches your encoder

For a regression test of this IDAT-only path, assert that sameFilteredBytes and sameOtherChunks are both true and check that the output is no larger. Another encoder may choose different PNG row filters and produce different filtered bytes for identical decoded samples. For that encoder, compare decoded samples at the original bit depth, including RGB under zero alpha, and check the required metadata separately.

The example checker targets static PNGs from known sources. It checks chunk CRCs and caps the inflated data size. Full PNG decoding and conformance checking are outside its scope. The run covered the compression engine and example commands in Node.js. Browser download behavior and compressed byte counts across browsers were outside this run.

## Specification and writing disclosure

Sections 5, 6, and 9–11 of the W3C PNG Third Edition cover chunk structure, alpha representation, scanline filtering, IDAT compression, and text chunks. [W3C PNG specification](https://www.w3.org/TR/2025/REC-png-3-20250624/)

AI assisted with fixture and checker design, drafting, and bilingual editing. The table records this run’s results. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[Image Compressor](https://sonictoollab.com/tools/image-compressor)** — Compress JPEG, PNG and WebP images locally

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/verify-lossless-png-compression). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
