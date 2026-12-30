---
title: "无损剥离 JPEG、PNG 与 WebP 元数据与排查陷阱"
canonical_url: "https://sonictoollab.com/zh-CN/articles/strip-image-metadata-jpeg-png-webp"
date_published: "2026-12-30"
date_modified: "2026-12-30"
category: "security"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/privacy-studio"
  - "https://sonictoollab.com/zh-CN/tools/image-compressor"
  - "https://sonictoollab.com/zh-CN/tools/image-converter"
---

# 无损剥离 JPEG、PNG 与 WebP 元数据与排查陷阱

很多人清理图片隐私时，直接用 Canvas 重新导出一份副本。这样做虽能丢掉大多数 EXIF 字段，却会破坏原始有损编码或增加体积，还可能漏掉开发者真正需要核验的容器细节。相反，直接在字节层剥离元数据块时，若忽略 JPEG 扫描后段与 EOI 尾随字节、PNG 未知辅助块与 IEND 尾随数据，或者 WebP 的 `VP8X` 标志位与奇数字节填充，就会出现元数据残留或文件头长度不匹配。本文用本地合成夹具实测 SonicToolLab 的容器级清理实现，逐块验证保留与移除范围。

## 三种容器的剥离边界与保留项

在 SonicToolLab 的 [隐私脱敏与元数据清理工作台](https://sonictoollab.com/zh-CN/tools/privacy-studio)（`app/utils/studio-image-metadata.ts`）中，`cleanImageMetadata` 直接按容器结构复制允许保留的段或数据块，不重新解码也不重新编码像素：

*   **JPEG：**移除 `APP1`（EXIF 与 XMP）、`APP13`（IPTC）、`COM`（`0xFFFE`）以及其他非白名单 `APPn` 段；在 `APP0 JFIF` 中截断第 16 字节之后的内嵌缩略图并把缩略图宽高清零；保留 `APP2 ICC_PROFILE\0` 与 `APP14 Adobe`；在遇到 `0xFFDA`（SOS）扫描段后继续向后扫描，移除多扫描夹杂的元数据段并在首个 `0xFFD9`（EOI）处截断尾随字节。
*   **PNG：**仅保留 `IHDR`、`PLTE`、`IDAT`、`IEND`、`tRNS`、`iCCP`、`sRGB`、`gAMA`、`cHRM`、`pHYs`、`sBIT`、`bKGD`、APNG 帧块（`acTL`/`fcTL`/`fdAT`）及 HDR 色彩块（`cICP`/`mDCV`/`cLLI`）。明确移除 `eXIf`、`tEXt`、`zTXt`、`iTXt`、`tIME` 及其他未列入白名单的辅助块，并在 `IEND` 后停止输出。
*   **WebP（RIFF）：**保留 `VP8` 、`VP8L`、`VP8X`、`ALPH`、`ICCP`、`ANIM`、`ANMF`；移除 `EXIF`、`XMP` 等未列入白名单的块（按 `size + (size % 2)` 跳过 RIFF 偶数字节填充）；在 `VP8X` 标志字节上执行 `& ~0x0c` 清除 EXIF（`0x08`）与 XMP（`0x04`）标志位，并重算 RIFF 主头部的 4 字节小端负载长度。

## 本地复现：构造 JPEG、PNG、WebP 合成夹具

在仓库根目录保存下方脚本为 `check-metadata.ts`，执行 `./node_modules/.bin/jiti check-metadata.ts` 即可直接调用 `app/utils/studio-image-metadata.ts`。脚本为三种格式分别注入了模拟相机型号（`TestCam`）、方向标签（`Orientation=6`）、上海示例 GPS（`31.2304, 121.4737`）、色彩配置块，以及各类隐蔽尾随数据（JFIF 缩略图、SOS 后置 XMP、EOI/IEND 尾随字节、PNG 未知辅助块与 WebP 奇数长度 EXIF/XMP）。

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

## 实测输出与逐项核验

2026-12-30（UTC）在 Linux 环境用 Node.js `v24.24.0` 通过 `jiti` 直接执行完整夹具检查，实测结果摘要如下：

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

<table><thead><tr><th scope="col">合成夹具</th><th scope="col">输入 → 输出字节</th><th scope="col">移除内容</th><th scope="col">关键保留校验</th></tr></thead><tbody><tr><th scope="row">JPEG</th><td>363 → 60 B</td><td>JFIF 缩略图、APP1 EXIF、APP13 IPTC、COM、SOS 后置 XMP、EOI 后 15 B 尾随字节</td><td><code>APP0(14B, [0,0])</code>, <code>APP2 ICC_PROFILE</code>, exact <code>SOS</code></td></tr><tr><th scope="row">PNG</th><td>381 → 90 B</td><td><code>eXIf</code>, <code>tEXt</code>, <code>iTXt</code>, <code>tIME</code>, <code>abCd</code>, IEND 后 10 B 尾随字节</td><td><code>IHDR</code>, <code>iCCP</code>, exact <code>IDAT</code>, <code>IEND</code></td></tr><tr><th scope="row">WebP</th><td>272 → 68 B</td><td><code>EXIF</code> (161 B + 1 B pad), <code>XMP </code>(25 B + 1 B pad)</td><td><code>VP8X 0x2c → 0x20</code>, <code>RIFF 264 → 60</code>, exact <code>ICCP</code> &amp; <code>VP8L</code></td></tr><tr><th scope="row">双扫描 JPEG</th><td>49 → 34 B</td><td>夹在两次 SOS 之间的 COM</td><td><code>SOS(18B)</code>, <code>SOS(12B)</code>, <code>EOI</code></td></tr></tbody></table>

## 三个常见排查陷阱

1.  **移除 EXIF 方向标签会导致竖拍图横躺：**在 JPEG 与 PNG 测试中，`details` 都解析出了 `Orientation: 6`，但无损剥离直接删掉了 `APP1` / `eXIf` 块，而像素流（`SOS` / `IDAT`）逐字节未改。如果原图依赖 `Orientation=6` 旋转显示，清理后必须在支持自动方向校正的流程中先将像素转正再剥离，否则接收端会把照片按传感器横向角度显示。关于方向标签与蒙版坐标对齐，可参考[《浏览器图像校验：魔数、EXIF 方向与像素上限》](https://sonictoollab.com/zh-CN/articles/image-validation-exif-security)。
2.  **WebP 清除数据块却不改 `VP8X` 标志位和 RIFF 长度：**若只删除 `EXIF` 与 `XMP` 块而不把 `VP8X` 标志从 `0x2c` 掩码到 `0x20`，或者忽略奇数长度块后的 1 字节填充（本例为 161 B 与 25 B），后续解码器会读错块边界或认为文件存在缺失块。
3.  **`details` 列表为空不代表文件不含 XMP 或尾随数据：**实测中，`readExif` 仅解析以 TIFF 头（`II`/`MM` + `42`）开头的 EXIF，因此 SOS 之后的 XMP `APP1` 段并未出现在 `details` 文本摘要里，但它依然被 `marker === 0xe1` 分支移除（`removed` 中出现了两次 `"EXIF / XMP"`）。判断隐私清理是否生效时，应检查输出二进制的标记/块列表，而不是只看解析摘要。

## 验证范围、参考规范与 AI 说明

本文全部结果来自本地合成最小二进制夹具与 Node.js `v24.24.0` 对 `cleanImageMetadata` 的直接调用；测试验证的是容器结构、块增删与字节保留行为，不涉及实际相机的复杂厂商 MakerNote 私有段、完整图像解码渲染或跨浏览器视觉显示。若需验证重压缩场景下的 PNG 像素无损性，请参阅[《如何验证 PNG 压缩是否严格无损》](https://sonictoollab.com/zh-CN/articles/verify-lossless-png-compression)。

*   [CIPA DC-008 EXIF 规范](https://www.cipa.jp/std/documents/download_e.html?DC-008-Translation-2023-E)
*   [W3C PNG 第三版规范（数据块与 eXIf/tEXt/iTXt）](https://www.w3.org/TR/2025/REC-png-3-20250624/)
*   [Google WebP RIFF 容器规范（VP8X 标志与奇数字节填充）](https://developers.google.com/speed/webp/docs/riff_container)

AI 协助设计合成夹具、编写并运行本地验证脚本、起草与编辑中英文正文；本文未经人工审阅。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[隐私脱敏与元数据清理](https://sonictoollab.com/zh-CN/tools/privacy-studio)** — 在本地脱敏文本和图片，清理照片与 PDF 的常见元数据，并移除链接追踪参数。
- **[图片压缩](https://sonictoollab.com/zh-CN/tools/image-compressor)** — 在本地压缩 JPEG、PNG 和 WebP 图片
- **[图片格式转换](https://sonictoollab.com/zh-CN/tools/image-converter)** — 在本地转换 JPEG、PNG 和 WebP 图片格式

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/strip-image-metadata-jpeg-png-webp)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
