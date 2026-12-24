---
title: "排查 BD-09 转 WGS-84 往返偏差与迭代反算"
canonical_url: "https://sonictoollab.com/zh-CN/articles/bd09-wgs84-roundtrip-residuals"
date_published: "2026-12-24"
date_modified: "2026-12-24"
category: "geospatial"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/coord-converter"
---

# 排查 BD-09 转 WGS-84 往返偏差与迭代反算

把一组 WGS-84 坐标转成 GCJ-02 再转成百度 BD-09，随后按原路转回 WGS-84，即使没有输错经纬度或颠倒轴顺序，上海测试点仍偏移约 2.14 米。很多人只把 `gcj02towgs84` 改成迭代反算，却发现偏差停在约 0.12 米不再收敛。本文拆解两步公式各自引入的残差、六位小数截断的影响，以及中国范围守卫对 BD-09 的不对称行为。

## 两步偏移都会留下单步反算误差

在 SonicToolLab 的 [坐标转换器](https://sonictoollab.com/zh-CN/tools/coord-converter)（`app/pages/tools/coord-converter.vue`）中，`WGS-84 → BD-09 → WGS-84` 实际串联了四个函数：`wgs84togcj02`、`gcj02tobd09`、`bd09togcj02` 和 `gcj02towgs84`。其中两处反算都是单步近似：

*   **`bd09togcj02`** 先减去固定平移 `(0.0065, 0.006)`，再用平移后的坐标去估算原本依赖 GCJ-02 输入的三角扰动项 `0.00002 * sin(lat * x_pi)` 与 `0.000003 * cos(lng * x_pi)`。自变量不同，单步反算无法精确抵消。
*   **`gcj02towgs84`** 直接把输入 GCJ-02 坐标再跑一次正向偏移，再用镜像公式 `[lng * 2 - mglng, lat * 2 - mglat]` 估算原值。因为偏移量在两处略有梯度差，单步镜像在东北与华东高纬度区域会留下数米残差。
*   **`outOfChina` 守卫不对称：**`wgs84togcj02` 与 `gcj02towgs84` 会检查矩形范围（经度 `72.004`–`137.8347`，纬度 `0.8293`–`55.8271`），而 `gcj02tobd09` 和 `bd09togcj02` 不做此检查。范围外坐标在 GCJ-02 一步不变，进入 BD-09 一步仍会被平移约 886 米。

## 本地复现：拆解六个测试点的残差

下面这段代码直接从当前仓库的 `app/pages/tools/coord-converter.vue` 读取数学函数，并用通用的三步不动点迭代 `fixedPointInverse` 对比单步反算。在仓库根目录运行 `node check-bd09.mjs` 即可复现。注意代码按经度在前、纬度在后的顺序传参；工具界面复制出的文本则是纬度在前，切勿混淆。

```
// Save as check-bd09.mjs in the repository root (Node.js 24)
const fs = await import("node:fs");
const src = fs.readFileSync("app/pages/tools/coord-converter.vue", "utf8");
const mathBlock = src
  .slice(src.indexOf("const x_pi ="), src.indexOf("// --- 2. 页面逻辑 ---"))
  .replace(/: number/g, "")
  .replace(/ as \[number, number\]/g, "");
const { wgs84togcj02, gcj02towgs84, gcj02tobd09, bd09togcj02, outOfChina } =
  new Function(
    `${mathBlock}\nreturn { wgs84togcj02, gcj02towgs84, gcj02tobd09, bd09togcj02, outOfChina };`
  )();

function fixedPointInverse(forward, targetLng, targetLat, iterations = 3) {
  let lng = targetLng;
  let lat = targetLat;
  for (let i = 0; i < iterations; i++) {
    const [estLng, estLat] = forward(lng, lat);
    lng -= estLng - targetLng;
    lat -= estLat - targetLat;
  }
  return [lng, lat];
}

function distMeters([lng1, lat1], [lng2, lat2]) {
  const toRad = (d) => (d * Math.PI) / 180;
  const dLat = toRad(lat2 - lat1);
  const dLng = toRad(lng2 - lng1);
  const a =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.sin(dLng / 2) ** 2;
  return 2 * 6371000 * Math.asin(Math.min(1, Math.sqrt(a)));
}

const fix6 = ([lng, lat]) => [Number(lng.toFixed(6)), Number(lat.toFixed(6))];
const probes = [
  ["Beijing", 116.397451, 39.909187],
  ["Shanghai", 121.4737, 31.2304],
  ["Chengdu", 104.075, 30.665],
  ["Shenzhen", 114.057868, 22.543099],
  ["Urumqi", 87.616848, 43.825592],
  ["Tokyo", 139.767125, 35.681236],
];

for (const [name, lng, lat] of probes) {
  const gcj = wgs84togcj02(lng, lat);
  const bd = gcj02tobd09(...gcj);
  const gcj1 = bd09togcj02(...bd);
  const wgs1 = gcj02towgs84(...gcj1);
  const gcjI = outOfChina(lng, lat) ? gcj1 : fixedPointInverse(gcj02tobd09, ...bd, 3);
  const wgsI = outOfChina(lng, lat) ? gcjI : fixedPointInverse(wgs84togcj02, ...gcjI, 3);
  const wgs1_6 = fix6(gcj02towgs84(...bd09togcj02(...fix6(bd))));
  console.log(
    name,
    "bdShift=" + distMeters(gcj, bd).toFixed(1) + "m",
    "bdInv1=" + distMeters(gcj, gcj1).toFixed(3) + "m",
    "full1=" + distMeters([lng, lat], wgs1).toFixed(3) + "m",
    "full1_6dp=" + distMeters([lng, lat], wgs1_6).toFixed(3) + "m",
    "both3=" + distMeters([lng, lat], wgsI).toFixed(6) + "m"
  );
}
```

## 实测输出与逐级拆解

2026-12-24（UTC）在 Linux 环境用 Node.js `v24.24.0` 执行上述脚本，球面距离模型取半径 6,371,000 米。原始输出如下：

```
Beijing bdShift=890.1m bdInv1=0.053m full1=0.105m full1_6dp=0.111m both3=0.000019m
Shanghai bdShift=901.3m bdInv1=0.115m full1=2.142m full1_6dp=2.134m both3=0.000223m
Chengdu bdShift=904.3m bdInv1=0.057m full1=0.357m full1_6dp=0.308m both3=0.000316m
Shenzhen bdShift=921.1m bdInv1=0.024m full1=1.068m full1_6dp=1.125m both3=0.000008m
Urumqi bdShift=857.0m bdInv1=0.070m full1=0.350m full1_6dp=0.411m both3=0.000324m
Tokyo bdShift=885.7m bdInv1=0.080m full1=0.080m full1_6dp=0.111m both3=0.079690m
```

<table><thead><tr><th scope="col">探测点（WGS-84 经度, 纬度）</th><th scope="col">GCJ→BD 偏移</th><th scope="col">BD 单步反算误差</th><th scope="col">全程单步（浮点 / 6 位）</th><th scope="col">双步 3 次迭代</th></tr></thead><tbody><tr><th scope="row">北京 (116.397451, 39.909187)</th><td>890.1 m</td><td>0.053 m</td><td>0.105 m / 0.111 m</td><td>0.000019 m</td></tr><tr><th scope="row">上海 (121.4737, 31.2304)</th><td>901.3 m</td><td>0.115 m</td><td>2.142 m / 2.134 m</td><td>0.000223 m</td></tr><tr><th scope="row">成都 (104.075, 30.665)</th><td>904.3 m</td><td>0.057 m</td><td>0.357 m / 0.308 m</td><td>0.000316 m</td></tr><tr><th scope="row">深圳 (114.057868, 22.543099)</th><td>921.1 m</td><td>0.024 m</td><td>1.068 m / 1.125 m</td><td>0.000008 m</td></tr><tr><th scope="row">乌鲁木齐 (87.616848, 43.825592)</th><td>857.0 m</td><td>0.070 m</td><td>0.350 m / 0.411 m</td><td>0.000324 m</td></tr><tr><th scope="row">东京 (139.767125, 35.681236，范围外)</th><td>885.7 m</td><td>0.080 m</td><td>0.080 m / 0.111 m</td><td>0.079690 m*</td></tr></tbody></table>

\* 上方脚本在 `outOfChina(lng, lat)` 为 `true` 时跳过迭代，因此东京保留了 `bd09togcj02` 单步反算的 `0.079690 m` 残差。

## 为什么只迭代 GCJ-02 仍会卡在 0.115 米，而 6 位小数另有上限

在同一次本地运行中，我们额外做了三组对照实验：

1.  **上海点只迭代 `gcj02towgs84`：**第 1 次迭代误差与单步镜像相同（`2.141730 m`），第 2 次降至 `0.118220 m`，第 3 次降至 `0.115233 m`，第 4、5、6 次全部停在 `0.115223 m`——恰好等于前面单测出的 `bd09togcj02` 误差（`0.115331 m`）。只有同时对 `gcj02tobd09` 做 3 次不动点反算，上海的浮点往返误差才落到 `0.000223 m`（约 0.2 毫米）。
2.  **1° 网格扫描（纬度 18°–53°、经度 75°–135°，共 2,196 点，未触及矩形边界逃逸）：**仅用单步 `gcj02towgs84`（不经过 BD-09）最大残差为 `4.847 m`（位于 `131, 53`）；单步 `bd09togcj02` 最大残差为 `0.188378 m`（位于 `127, 52`）；串联单步全程最大残差为 `4.900 m`（位于 `135, 53`）；只迭代 GCJ-02 降至 `0.188559 m`（位于 `127, 52`）；两步均执行 3 次不动点迭代后，最大残差降至 `0.001229 m`（约 1.2 毫米，位于 `134, 51`）。
3.  **六位小数截断：**工具输出的 `toFixed(6)` 精度约 `0.000001°`（纬度方向 1 格约 `0.111 m`）。在上海探测点上，即使两步都执行 3 次迭代，一旦先把中间的 BD-09 坐标四舍五入到 6 位小数再反算，浮点误差会回升至 `0.062837 m`（该点输出再取 6 位时恰好回到 `0.000000 m`；北京在同样条件下浮点误差为 `0.027 m`、6 位取整为 `0.000 m`；而在单步转换器下，北京和东京 6 位输出均落在 `0.111 m` 偏差上）。若流水线需要多次往返，中间结果应保留至少 8 位小数，更稳妥的做法是始终保存原始 WGS-84 坐标。

## 矩形边界与境外坐标的排查要点

对 `137.83469, 35.0`（矩形东边界内侧）执行相同拆解时，单步转换器的全程往返误差为 `457.029 m`（6 位小数下为 `457.037 m`），带守卫的双步 3 次迭代仍停在 `457.016 m`（6 位小数下为 `457.026 m`）。原因在于正向 `wgs84togcj02` 把点推到了 `137.8347` 外侧，反向 `gcj02towgs84` 触发了范围守卫直接原样返回，迭代也无法修正。此外，如果批量 CSV 中混入东京等境外点，经 `WGS-84 → BD-09` 会产生 `885.721 m` 偏移（`WGS-84 → GCJ-02` 则为 `0.000 m`）。处理跨境数据时，必须先核对地图 SDK 的实际坐标系要求，不要盲目假设“境外坐标一定无偏移”。

## 验证范围、参考来源与 AI 说明

本文全部数值仅衡量 SonicToolLab 本地近似函数在自洽往返下的数学残差与分支行为，不代表任何地图供应商的测绘真值，也不构成实际路网落点误差承诺。重复转换与漏转排查可参考前文[《排查 WGS-84 到 GCJ-02 的重复转换》](https://sonictoollab.com/zh-CN/articles/debug-double-gcj02-conversion)和[《Web 地图坐标系指南》](https://sonictoollab.com/zh-CN/articles/coord-systems)。

*   [百度地图 JSAPI 4.0 坐标系文档](https://lbsyun.baidu.com/docs/jsapi?title=jsapi4%2Fguide%2Fconcept%2Fcoord)
*   [高德地图 JS API 2.0 坐标转换文档](https://lbs.amap.com/api/javascript-api-v2/guide/transform/convertfrom)
*   [RFC 7946（GeoJSON 坐标系规范）](https://www.rfc-editor.org/rfc/rfc7946.html#section-4)

AI 协助设计实验、编写并运行本地 Node.js 脚本、起草与编辑中英文正文；本文未经人工审阅。 [编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[经纬度坐标转换](https://sonictoollab.com/zh-CN/tools/coord-converter)** — 将经纬度坐标转换为其他格式，如度分秒

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/bd09-wgs84-roundtrip-residuals)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
