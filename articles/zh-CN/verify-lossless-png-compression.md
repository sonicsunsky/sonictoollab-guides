---
title: "如何验证 PNG 压缩是否严格无损"
canonical_url: "https://sonictoollab.com/zh-CN/articles/verify-lossless-png-compression"
date_published: "2026-12-16"
date_modified: "2026-12-16"
category: "vision"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/image-compressor"
---

# 如何验证 PNG 压缩是否严格无损

验证结论：严格无损模式可缩小 IDAT 体积，同时完整保留 16 位色深、透明像素 RGB 与非 IDAT 元数据块

现在就可以在浏览器本地免费试跑公开 PNG 样例（2,995 B → 998 B），再对照下方 Node.js 脚本自行复核。

[打开本地无损 PNG 压缩](https://sonictoollab.com/zh-CN/tools/image-compressor)

压缩后的 PNG 可以更小，同时保留 16 位颜色、完全透明像素里的 RGB 值和文本注释。要核对这些数据，用本地脚本分别比较解压后的图像数据和其余数据块。

## 核对 IDAT 解压后的字节

按顺序拼接 PNG 中所有 IDAT 块的数据部分，即可得到一个 zlib 流，块边界可以切在流的任意位置。严格无损模式会解压并重新压缩该流，原样保留其余数据块。如果候选文件没有更小，工具会保留原文件。重新压缩可能改变整文件的哈希值。对照解压后的扫描行（含过滤器字节）和其余块，就能检查这条处理路径的保留范围。

## 生成样本并压缩一次

1.  将下方脚本保存为 `check-png.mjs`，用 Node.js 24 在一个空目录中运行第一条命令。它生成三张 64 × 32 的静态 PNG，位深为每通道 16 位。
2.  在[图片压缩工具](https://sonictoollab.com/zh-CN/tools/image-compressor)中选择“严格无损”，添加 `source.png`，将输出保存为 `source-compressed.png`。如果工具保留了原件，也将下载文件保存为这个名字。
3.  在同一目录运行余下三条命令，分别检查压缩结果、透明像素的 RGB 变化以及文本块丢失。脚本在本地读取文件并打印比较结果。

```
node check-png.mjs --fixtures
node check-png.mjs source.png source-compressed.png
node check-png.mjs source.png changed-transparent-rgb.png
node check-png.mjs source.png without-text.png
```

展开 check-png.mjs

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

## 区分重新压缩、样本变化与元数据丢失

2026-12-16 用 Node.js 24.21.0 运行示例脚本，并在同一进程中直接调用本站的严格无损压缩引擎。下表均以 source.png 为参照。源文件使用零级 zlib 压缩，特意留出重新压缩的空间；这组字节数只代表该合成样本。

<table><thead><tr><th scope="col">对照文件</th><th scope="col">文件字节数</th><th scope="col">IDAT 块数</th><th scope="col"><code>sameFile</code></th><th scope="col"><code>sameFilteredBytes</code></th><th scope="col"><code>sameOtherChunks</code></th></tr></thead><tbody><tr><th scope="row"><code>source.png</code></th><td>16533</td><td>2</td><td><code>true</code></td><td><code>true</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>source-compressed.png</code></th><td>212</td><td>1</td><td><code>false</code></td><td><code>true</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>changed-transparent-rgb.png</code></th><td>16533</td><td>2</td><td><code>false</code></td><td><code>false</code></td><td><code>true</code></td></tr><tr><th scope="row"><code>without-text.png</code></th><td>16496</td><td>2</td><td><code>false</code></td><td><code>true</code></td><td><code>false</code></td></tr></tbody></table>

*   **严格无损输出。** 两个 IDAT 块合并为一个，扫描行和非 IDAT 块均逐字节一致。把这份输出再次交给同一引擎，结果仍为 212 字节，且与第一次输出完全相同。
*   **颜色值变化。** 将最左一列完全透明像素的红色样本值从 41 改为 42。在正常透明度合成下，该列仍不可见，但扫描行对照检测到了变化。文件大小也与源文件相同。
*   **文本块丢失。** 移除存有合成注释的 tEXt 块后，扫描行仍相同，但其余块的字节对照失败。只检查像素会漏掉这个变化。

## 把检查用在正确的处理路径上

如果你要回归测试这条只重新压缩 IDAT 的路径，断言 sameFilteredBytes 和 sameOtherChunks 均为 true，另外检查输出字节数没有增加。若其他编码器会重新选择 PNG 行过滤器，即使还原后的像素样本相同，扫描行字节也可能改变。此时应解码并比较原始位深下的样本（包括透明像素中的 RGB），再单独比较所需元数据。

示例检查器面向已知来源的静态 PNG，检查块 CRC 并限制解压输出大小。它没有实现完整的 PNG 解码和格式校验。实测覆盖 Node.js 中的压缩引擎和示例命令，不涉及不同浏览器的下载行为或压缩字节数。

## 规范与写作说明

W3C PNG 第三版规范的第 5、6、9–11 节分别说明数据块结构、透明度表示、扫描行过滤、IDAT 压缩和文本块。 [W3C PNG 规范](https://www.w3.org/TR/2025/REC-png-3-20250624/)

AI 辅助设计样本和检查脚本，并起草、编辑双语正文。表中数值来自本次运行。[编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[图片压缩](https://sonictoollab.com/zh-CN/tools/image-compressor)** — 在本地压缩 JPEG、PNG 和 WebP 图片

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/verify-lossless-png-compression)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
