---
title: "排查 WGS-84 到 GCJ-02 的重复转换"
canonical_url: "https://sonictoollab.com/zh-CN/articles/debug-double-gcj02-conversion"
date_published: "2026-12-14"
date_modified: "2026-12-14"
category: "geospatial"
locale: "zh-CN"
tools:
  - "https://sonictoollab.com/zh-CN/tools/coord-converter"
---

# 排查 WGS-84 到 GCJ-02 的重复转换

地图标记偏移几百米，可能是原始 WGS-84 坐标未经转换就传给了地图，也可能是已经转成 GCJ-02 的坐标又被当作 WGS-84 处理了一次。以下用一组人工设定的经纬度复现两种错误，并说明如何在应用与地图 SDK 的交接处定位问题。

## 用同一组坐标复现漏转和重复转换

1.  打开[坐标转换器](https://sonictoollab.com/zh-CN/tools/coord-converter)，选择 WGS-84，分别输入经度 `104.075000` 和纬度 `30.665000`。记下 GCJ-02 和 BD-09 结果。设本例的地图接口要求 GCJ-02，一次转换后的 GCJ-02 结果作为本地对照。
2.  把刚得到的 GCJ-02 坐标填回经度和纬度字段，先将输入类型设为 GCJ-02。GCJ-02 结果应保持原值。再把输入类型改为 WGS-84，数值保持原样。新的 GCJ-02 结果就是把已转换坐标错标后再次转换的结果。

表格按经度、纬度排列。转换器复制到剪贴板的文本按纬度、经度排列。复现时按字段名填入，避免把轴顺序错误混入实验。

## 距离相同，坐标却向不同方向偏移

2026-12-14 用 Node.js 24.21.0 执行了当前转换器源码中的转换函数和结果计算。下表记录六位小数的结果。距离以一次转换后的 GCJ-02 坐标为起点，用半径 6371 千米的球面模型计算，四舍五入到米。

<table><thead><tr><th scope="col">传给 GCJ-02 接口的数据</th><th scope="col">经度、纬度</th><th scope="col">距本地对照（米）</th></tr></thead><tbody><tr><th scope="row">漏转，直接传入 WGS-84</th><td><code>104.075000, 30.665000</code></td><td>360</td></tr><tr><th scope="row">转换一次，或直接传入已有的 GCJ-02</th><td><code>104.077523, 30.662593</code></td><td>0</td></tr><tr><th scope="row">将 GCJ-02 错标为 WGS-84 后再次转换</th><td><code>104.080049, 30.660188</code></td><td>360</td></tr><tr><th scope="row">误传 BD-09 结果</th><td><code>104.084056, 30.668473</code></td><td>904</td></tr></tbody></table>

漏转和重复转换在本例中都相差约 360 米。漏转的坐标在对照点西北，重复转换的坐标在东南。误用 BD-09 则得到另一组合法经纬度，偏差约 904 米。这些方向和距离只描述本次样例。排查时应比对经纬度和声明的坐标系，再核对哪一步改变了它们。

再用经度 12.250000、纬度 47.250000 重做第一步。当前实现的矩形范围判断会跳过 WGS-84 到 GCJ-02 的变换，两组数值相同。用这个点测试时，即使选错了输入类型，也可能看不出变化。回归测试应另外保留一个确实发生转换的点。

## 在应用与地图 SDK 交接处找出重复转换

1.  用同一个合成测试点核对三处数据：进入应用时的经纬度和坐标系、应用转换后的值和坐标系、传给标记组件前的最终值和坐标系。若有 SDK 转换调用，同时核对传入的来源类型及回调结果。
2.  选定一处负责 WGS-84 到 GCJ-02 的转换。例如，高德 JS API 2.0 的 AMap.convertFrom 接受类型为 gps 的原始 GPS 坐标，返回高德坐标。如果应用端已经转换为目标坐标，就检查后续代码是否仍把它标为 gps。使用百度时，先核对所用 SDK 的输入坐标配置。百度地图 JSAPI 4.0 默认使用 BD-09，也支持声明全局使用 GCJ-02。
3.  在集成测试中，用同一个要求 GCJ-02 的接口检验两种输入：WGS-84 输入应转换一次，GCJ-02 输入应直接通过。断言交接处的坐标系、转换调用次数和预期坐标。如需核对真实地图位置，应另用目标 SDK 中已知位置的对照点。

本次验证覆盖本地转换器的数值和分支。矩形范围和距离仅用于解释本地实现和合成样例。供应商的服务范围与实际落点需在目标 SDK 中另行核验。

## 官方文档与写作说明

*   [高德地图 JS API 2.0 坐标转换](https://lbs.amap.com/api/javascript-api-v2/guide/transform/convertfrom)
*   [百度地图 JSAPI 4.0 坐标系](https://lbsyun.baidu.com/docs/jsapi?title=jsapi4%2Fguide%2Fconcept%2Fcoord)

AI 辅助设计测试、起草正文和编辑双语版本。表中的坐标来自本次执行的本地代码。[编辑政策](https://sonictoollab.com/zh-CN/editorial-policy)

---

## 体验本文对应的在线工具

- **[经纬度坐标转换](https://sonictoollab.com/zh-CN/tools/coord-converter)** — 将经纬度坐标转换为其他格式，如度分秒

> 本文原文与可复现验证记录首发于 [SonicToolLab](https://sonictoollab.com/zh-CN/articles/debug-double-gcj02-conversion)，更多免费本地浏览器工具与 AI 工作台请访问 [sonictoollab.com](https://sonictoollab.com/zh-CN)。
