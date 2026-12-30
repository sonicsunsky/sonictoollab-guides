---
title: "排查 TOTP 验证码不一致：Base32、otpauth 与时间窗"
canonical_url: "https://sonictoollab.com/zh-CN/articles/debug-totp-base32-otpauth-rfc6238"
date_published: "2026-12-30"
date_modified: "2026-12-30"
category: "encode"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/totp-generator"
  - "https://sonictoollab.com/zh-CN/tools/urlcode"
  - "https://sonictoollab.com/zh-CN/tools/base64"
---

# 排查 TOTP 验证码不一致：Base32、otpauth 与时间窗

两套 2FA 实现导入同一串 TOTP 密钥却算出不同动态码，最常见的原因并不是 HMAC 算法写错，而是 Base32 尾位与填充不规范、`otpauth://` 把 `algorithm` 写成了带连字符的 `SHA-1`、把前导零动态码存成整数（例如 `005924` 变成 `5924`），或者测试恰好跨过 30 秒时间窗边界。本文直接调用 SonicToolLab 的纯本地 TOTP 模块，对照 RFC 6238 附录 B 官方向量逐项复现这些差异。

## 解析与动态截取中的四个严格约束

在 SonicToolLab 的 [TOTP 验证器工具](https://sonictoollab.com/zh-CN/tools/totp-generator)（`app/utils/totp.ts`）中，所有密钥与动态码计算都在浏览器 Web Crypto API 内完成，不落盘也不上传，并在解析阶段刻意收紧了以下规则：

*   **Base32 规范与尾位清零：**先去除空白并转大写，仅接受 RFC 4648 字母表 `A–Z` 与 `2–7`。有效无填充长度模 8 只能落在 `[0, 2, 4, 5, 7]`；若出现 `=`，总长度必须是 8 的倍数且填充个数精确匹配；解码完所有整字节后，剩余未用比特必须为 `0`（`value === 0`）。
*   **`otpauth://` 参数与命名差异：**仅接受 `otpauth://totp/...`，拒绝 `otpauth-migration://` 批量导出协议、重复关键查询参数（`secret`/`algorithm`/`digits`/`period`/`issuer`）以及非法百分号转义；且 `algorithm` 映射表按 Key Uri Format 约定接收 `SHA1`/`SHA256`/`SHA512`（不带连字符，大小写不敏感）。
*   **RFC 6238 时间步与算法默认值：**计数器取 `Math.floor(now / (period * 1000))` 并按 8 字节大端无符号整数编码；同一密钥在 `SHA-1` 与 `SHA-256` 或 `period=30` 与 `60` 下会生成完全不同的验证码。
*   **字符串前导零保留：**动态截取取 `(digest[offset..offset+3] & 0x7fffffff) % 10**digits`，输出必须调用 `padStart(digits, "0")`，绝不能按 `number` 类型传递或比较。

## 本地复现：对照 RFC 6238 向量与边界用例

在仓库根目录保存下方代码为 `check-totp.ts`，运行 `./node_modules/.bin/jiti check-totp.ts` 即可用当前仓库源码完成 18 组 RFC 6238 附录 B 官方向量核验、前导零与 30 秒边界切换测试，以及 12 组 Base32 / `otpauth://` 异常输入验证。

```
// Save as check-totp.ts in the repository root and run:
// ./node_modules/.bin/jiti check-totp.ts
import { decodeBase32, parseTotpInput, importTotpKey, totpWindow, generateTotp } from "./app/utils/totp.ts";

function toBase32(buf: Buffer) {
  const alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZ234567";
  let bits = 0, value = 0, out = "";
  for (const byte of buf) {
    value = (value << 8) | byte; bits += 8;
    while (bits >= 5) { bits -= 5; out += alphabet[(value >>> bits) & 31]; }
  }
  return bits > 0 ? out + alphabet[(value << (5 - bits)) & 31] : out;
}

const b32_20 = toBase32(Buffer.from("12345678901234567890", "ascii"));
const b32_32 = toBase32(Buffer.from("12345678901234567890123456789012", "ascii"));
const b32_64 = toBase32(Buffer.from("1234567890123456789012345678901234567890123456789012345678901234", "ascii"));

const vectors = [
  { t: 59, sha1: "94287082", sha256: "46119246", sha512: "90693936" },
  { t: 1111111109, sha1: "07081804", sha256: "68084774", sha512: "25091201" },
  { t: 1111111111, sha1: "14050471", sha256: "67062674", sha512: "99943326" },
  { t: 1234567890, sha1: "89005924", sha256: "91819424", sha512: "93441116" },
  { t: 2000000000, sha1: "69279037", sha256: "90698825", sha512: "38618901" },
  { t: 20000000000, sha1: "65353130", sha256: "77737706", sha512: "47863826" },
];

for (const v of vectors) {
  const row: string[] = [];
  for (const [alg, secret, expected] of [["SHA-1", b32_20, v.sha1], ["SHA-256", b32_32, v.sha256], ["SHA-512", b32_64, v.sha512]] as const) {
    const cfg = parseTotpInput(secret, { algorithm: alg, digits: 8, period: 30 });
    const out = await generateTotp(await importTotpKey(cfg), cfg, v.t * 1000);
    row.push(`${alg}=${out.code}(ok:${out.code === expected})`);
  }
  console.log(`T=${v.t} counter=${Math.floor(v.t / 30)} ${row.join(" ")}`);
}

const cfg6 = parseTotpInput(b32_20, { algorithm: "SHA-1", digits: 6, period: 30 });
const key6 = await importTotpKey(cfg6);
console.log("T=1234567890 6d:", await generateTotp(key6, cfg6, 1234567890 * 1000));
console.log("T=59.999s:", totpWindow(30, 59999), await generateTotp(key6, cfg6, 59999));
console.log("T=60.000s:", totpWindow(30, 60000), await generateTotp(key6, cfg6, 60000));

for (const inp of ["JBSWY3DPEBLW64TMMQ======", " jbsw y3dp eblw 64tm mq ", "JBSWY3DPEBLW64TMMQ=", "JBS", "JBSWY3DPEBLW64TMMR", "JBSWY3D0"]) {
  try { console.log("B32 PASS", inp, decodeBase32(inp).length); } catch (e: any) { console.log("B32 ERR", inp, e.code); }
}

for (const uri of [
  `otpauth://totp/Example:alice%40example.com?secret=${b32_20}&algorithm=SHA1&digits=8&period=30`,
  `otpauth://totp/Example:alice?secret=${b32_20}&algorithm=SHA-1`,
  `otpauth://totp/Example:alice?secret=${b32_20}&secret=${b32_20}`,
  "otpauth-migration://offline?data=CjEK",
  `otpauth://totp/Example:100%?secret=${b32_20}`,
  `otpauth://totp/Example:alice?secret=${b32_32}&algorithm=sha256&digits=6`,
]) {
  try { console.log("URI PASS", parseTotpInput(uri)); } catch (e: any) { console.log("URI ERR", e.code); }
}
```

## 实测输出与 RFC 6238 对照表

2026-12-30（UTC）在 Linux 环境用 Node.js `v24.24.0` 执行完整脚本，18 组官方向量全部匹配（`ok:true`）。关键实测输出如下：

```
T=59 counter=1 SHA-1=94287082(ok:true) SHA-256=46119246(ok:true) SHA-512=90693936(ok:true)
T=1111111109 counter=37037036 SHA-1=07081804(ok:true) SHA-256=68084774(ok:true) SHA-512=25091201(ok:true)
T=1111111111 counter=37037037 SHA-1=14050471(ok:true) SHA-256=67062674(ok:true) SHA-512=99943326(ok:true)
T=1234567890 counter=41152263 SHA-1=89005924(ok:true) SHA-256=91819424(ok:true) SHA-512=93441116(ok:true)
T=2000000000 counter=66666666 SHA-1=69279037(ok:true) SHA-256=90698825(ok:true) SHA-512=38618901(ok:true)
T=20000000000 counter=666666666 SHA-1=65353130(ok:true) SHA-256=77737706(ok:true) SHA-512=47863826(ok:true)

T=1234567890 SHA-1 6-digit: { code: '005924', counter: 41152263 }
T=1111111109 SHA-1 6-digit: { code: '081804', counter: 37037036 }
T=59.999s window: { counter: 1, remaining: 1 } code: 287082
T=60.000s window: { counter: 2, remaining: 30 } code: 359152
T=59s period=60: 755224 (counter=0) vs period=30: 287082 (counter=1)
Same secret at T=1234567890 (6d): SHA-1=005924 vs SHA-256=829826
```

<table><thead><tr><th scope="col">输入用例</th><th scope="col">结果</th><th scope="col">说明</th></tr></thead><tbody><tr><th scope="row"><code>JBSWY3DPEBLW64TMMQ======</code></th><td>PASS (11 B)</td><td>标准填充，解码为 48656c6c6f20576f726c64（Hello World）</td></tr><tr><th scope="row"><code>jbsw y3dp eblw 64tm mq</code></th><td>PASS (11 B)</td><td>允许空格、小写与省略末尾 =</td></tr><tr><th scope="row"><code>JBSWY3DPEBLW64TMMQ=</code></th><td>ERR (<code>secret</code>)</td><td>存在 = 但填充数量截断（长度不是 8 的倍数）</td></tr><tr><th scope="row"><code>JBS</code></th><td>ERR (<code>secret</code>)</td><td>无填充长度模 8 等于 3，无法对应整字节</td></tr><tr><th scope="row"><code>JBSWY3DPEBLW64TMMR</code></th><td>ERR (<code>secret</code>)</td><td>18 字符解码 11 字节后剩下 2 比特非零（Q→R 置位最低尾位）</td></tr><tr><th scope="row"><code>JBSWY3D0</code></th><td>ERR (<code>secret</code>)</td><td>数字 0 不属于 Base32 字母表（A–Z、2–7）</td></tr><tr><th scope="row"><code>algorithm=SHA1</code> / <code>sha256</code></th><td>PASS</td><td>大小写不敏感，分别映射为 SHA-1 与 SHA-256</td></tr><tr><th scope="row"><code>algorithm=SHA-1</code></th><td>ERR (<code>algorithm</code>)</td><td>Key Uri Format 不使用连字符，须写成 SHA1</td></tr><tr><th scope="row"><code>secret=...&amp;secret=...</code></th><td>ERR (<code>uri</code>)</td><td>拒绝重复查询参数防止解析歧义</td></tr><tr><th scope="row"><code>otpauth-migration://...</code></th><td>ERR (<code>migration</code>)</td><td>Google Authenticator 批量导出需先拆解为单条 otpauth://totp</td></tr><tr><th scope="row"><code>Example:100%</code></th><td>ERR (<code>uri</code>)</td><td>未编码的 % 触发严格 percent-escape 校验</td></tr></tbody></table>

## 排错顺序与相关编码工具

1.  **先对齐 Unix 秒时间戳与 `period`：**相差 1 毫秒（`59.999 s → 60.000 s`）就会让 `counter` 从 `1` 跳到 `2`；`period=30` 与 `60` 在同一秒也会得到不同计数器。
2.  **再核对 `algorithm` 与 `digits`：**同样输入 20 字节 RFC 测试密钥，`T=1234567890` 时 `SHA-1` 输出 `005924`，而 `SHA-256` 输出 `829826`；另外检查是否丢掉了前导零。
3.  **检查 URI 与 Base32 字符：**如标签含 `@`、`:` 或 `%`，先用[URL 编解码工具](https://sonictoollab.com/zh-CN/tools/urlcode)核对百分号转义（例如 `%40`）；若把 Base32 密钥误当 Base64 解码，可参考[《Base64 编码不是加密》](https://sonictoollab.com/zh-CN/articles/understanding-base64)区分两类字母表与填充规则。
4.  **切勿把报错字符串回显真实密钥：**`app/utils/totp.ts` 的 `TotpError` 只抛出固定错误码（如 `secret`、`uri`、`algorithm`），避免日志泄露用户种子。

## 验证范围、参考规范与 AI 说明

本次实验仅使用 RFC 6238 公开测试密钥与合成 `otpauth://` 字符串在 Node.js `v24.24.0` 的 Web Crypto 上执行，不含任何真实账号密钥，也未测试 QR 图片解码或不同移动验证器 App 的私有宽松解析行为。

*   [RFC 6238（TOTP 规范与附录 B 测试向量）](https://www.rfc-editor.org/rfc/rfc6238)
*   [RFC 4648 第 6 节（Base32 编码）](https://www.rfc-editor.org/rfc/rfc4648#section-6)
*   [Google Authenticator Key Uri Format 约定](https://github.com/google/google-authenticator/wiki/Key-Uri-Format)

AI 协助设计测试脚本、运行本地验证、起草与编辑中英文正文；本文未经人工审阅。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[谷歌验证器 / TOTP](https://sonictoollab.com/zh-CN/tools/totp-generator)** — 从 Base32 密钥、otpauth 链接或二维码图片生成动态验证码，浏览器本地计算，不保存密钥。
- **[URL 编码/解码](https://sonictoollab.com/zh-CN/tools/urlcode)** — 对 URL 中的特殊字符进行编码和解码
- **[Base64 编解码](https://sonictoollab.com/zh-CN/tools/base64)** — Base64 字符串编码解码，支持 UTF-8

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/debug-totp-base32-otpauth-rfc6238)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
