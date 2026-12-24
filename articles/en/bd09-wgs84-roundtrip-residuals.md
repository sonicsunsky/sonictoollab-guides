---
title: "Debug BD-09 to WGS-84 Round-Trip Drift"
canonical_url: "https://sonictoollab.com/articles/bd09-wgs84-roundtrip-residuals"
date_published: "2026-12-24"
date_modified: "2026-12-24"
category: "geospatial"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/coord-converter"
---

# Debug BD-09 to WGS-84 Round-Trip Drift

Convert a WGS-84 point to GCJ-02, chain it to Baidu BD-09, and convert straight back to WGS-84. Even with the right signs and axis order, the Shanghai probe lands about 2.14 m from the start. Developers who replace only `gcj02towgs84` with an iterative inverse hit a floor around 0.12 m. Here is where each fraction of a metre comes from, how 6-decimal rounding interacts with it, and how the rectangular bounds guard treats BD-09 differently from GCJ-02.

## Both stages leave a one-step inverse residual

In SonicToolLab’s [Coordinate Converter](https://sonictoollab.com/tools/coord-converter) (`app/pages/tools/coord-converter.vue`), the `WGS-84 → BD-09 → WGS-84` chain runs four functions: `wgs84togcj02`, `gcj02tobd09`, `bd09togcj02`, and `gcj02towgs84`. Both inverse functions use a single-step approximation:

*   **`bd09togcj02`** subtracts the constant shift `(0.0065, 0.006)` and then evaluates the trigonometric terms `0.00002 * sin(lat * x_pi)` and `0.000003 * cos(lng * x_pi)` at the shifted coordinates rather than the original GCJ-02 input. Because the inputs differ, one step cannot cancel the forward offset exactly.
*   **`gcj02towgs84`** evaluates the forward shift at the GCJ-02 point and mirrors it with `[lng * 2 - mglng, lat * 2 - mglat]`. Where the shift gradient changes across a few hundred metres, that single mirror step leaves multi-metre drift.
*   **Asymmetric bounds guard:** `wgs84togcj02` and `gcj02towgs84` skip conversion outside the rectangle (longitude `72.004`–`137.8347`, latitude `0.8293`–`55.8271`), while `gcj02tobd09` and `bd09togcj02` have no guard. A point outside the box stays unchanged in GCJ-02 yet still shifts roughly 886 m when converted to BD-09.

## Replay locally: decompose residuals across six probes

This script reads the math functions directly from `app/pages/tools/coord-converter.vue` and compares single-step inverses against a 3-iteration fixed-point solver (`fixedPointInverse`). Run `node check-bd09.mjs` from the repository root to replay it. Arguments follow `[lng, lat]` order, whereas the converter’s clipboard output puts latitude first.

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

## Measured output and stage breakdown

Executed on 2026-12-24 (UTC) on Linux with Node.js `v24.24.0` using a 6,371,000 m spherical Earth model. Exact stdout:

```
Beijing bdShift=890.1m bdInv1=0.053m full1=0.105m full1_6dp=0.111m both3=0.000019m
Shanghai bdShift=901.3m bdInv1=0.115m full1=2.142m full1_6dp=2.134m both3=0.000223m
Chengdu bdShift=904.3m bdInv1=0.057m full1=0.357m full1_6dp=0.308m both3=0.000316m
Shenzhen bdShift=921.1m bdInv1=0.024m full1=1.068m full1_6dp=1.125m both3=0.000008m
Urumqi bdShift=857.0m bdInv1=0.070m full1=0.350m full1_6dp=0.411m both3=0.000324m
Tokyo bdShift=885.7m bdInv1=0.080m full1=0.080m full1_6dp=0.111m both3=0.079690m
```

<table><thead><tr><th scope="col">Probe (WGS-84 lng, lat)</th><th scope="col">GCJ→BD shift</th><th scope="col">BD 1-step inv</th><th scope="col">Full 1-step (raw / 6dp)</th><th scope="col">Both 3-iter</th></tr></thead><tbody><tr><th scope="row">Beijing (116.397451, 39.909187)</th><td>890.1 m</td><td>0.053 m</td><td>0.105 m / 0.111 m</td><td>0.000019 m</td></tr><tr><th scope="row">Shanghai (121.4737, 31.2304)</th><td>901.3 m</td><td>0.115 m</td><td>2.142 m / 2.134 m</td><td>0.000223 m</td></tr><tr><th scope="row">Chengdu (104.075, 30.665)</th><td>904.3 m</td><td>0.057 m</td><td>0.357 m / 0.308 m</td><td>0.000316 m</td></tr><tr><th scope="row">Shenzhen (114.057868, 22.543099)</th><td>921.1 m</td><td>0.024 m</td><td>1.068 m / 1.125 m</td><td>0.000008 m</td></tr><tr><th scope="row">Urumqi (87.616848, 43.825592)</th><td>857.0 m</td><td>0.070 m</td><td>0.350 m / 0.411 m</td><td>0.000324 m</td></tr><tr><th scope="row">Tokyo (139.767125, 35.681236, outside)</th><td>885.7 m</td><td>0.080 m</td><td>0.080 m / 0.111 m</td><td>0.079690 m*</td></tr></tbody></table>

\* The script skips iteration when `outOfChina(lng, lat)` is `true`, so Tokyo retains the single-step `bd09togcj02` residual of `0.079690 m`.

## Why fixing only GCJ-02 stalls at 0.115 m, plus the 6-decimal floor

Three companion checks in the same local run isolate each remaining ceiling:

1.  **Iterating only `gcj02towgs84` on Shanghai:** iteration 1 matched the mirror formula (`2.141730 m`), iteration 2 dropped to `0.118220 m`, iteration 3 reached `0.115233 m`, and iterations 4 through 6 plateaued at `0.115223 m`—matching the standalone `bd09togcj02` error (`0.115331 m`). Iterating `gcj02tobd09` as well brought the full float round-trip error down to `0.000223 m` (0.2 mm).
2.  **1° grid scan (lat 18°–53°, lng 75°–135°, 2,196 points, 0 boundary escapes):** single-step `gcj02towgs84` alone peaked at `4.847 m` (at `131, 53`); single-step `bd09togcj02` alone peaked at `0.188378 m` (at `127, 52`); the chained single-step converter peaked at `4.900 m` (at `135, 53`); iterating GCJ-02 only peaked at `0.188559 m` (at `127, 52`); iterating both stages 3 times lowered the peak to `0.001229 m` (about 1.2 mm, at `134, 51`).
3.  **Six-decimal rounding floor:** `toFixed(6)` quantizes coordinates to `0.000001°` (roughly `0.111 m` in latitude). On Shanghai, even with 3 iterations at both stages, rounding the intermediate BD-09 value to 6 decimals raises the float residual to `0.062837 m` (rounding that output back to 6 decimals landed on `0.000000 m`; Beijing hit `0.027 m` float / `0.000 m` at 6 decimals under the same setup, while the single-step converter left `0.111 m` on both Beijing and Tokyo). Keep raw WGS-84 as the source of truth; if an intermediate coordinate must travel across steps, keep at least 8 decimal places.

## Checks for boundary edges and overseas points

On `137.83469, 35.0` (just inside the rectangle’s east edge), the single-step converter returned a `457.029 m` round-trip error (`457.037 m` at 6 decimals), and the guarded 3-iteration solver still stopped at `457.016 m` (`457.026 m` at 6 decimals). The forward step pushed the point past `137.8347`, so the inverse hit the bounds guard and returned the shifted point unchanged—no iteration fixes a mismatched guard. Separately, mixing overseas points such as Tokyo into a BD-09 batch applies an `885.721 m` shift even though `WGS-84 → GCJ-02` moves it `0.000 m`. Always check each SDK’s declared coordinate contract rather than assuming overseas rows stay untouched.

## Scope, references, and AI disclosure

All measurements describe self-consistency residuals and branching in SonicToolLab’s local approximation functions. They do not establish surveyed accuracy or live provider placement error. For skipped or repeated forward transforms, see [Debug Double WGS-84 to GCJ-02 Conversion](https://sonictoollab.com/articles/debug-double-gcj02-conversion) and [Coordinate Systems for Web Mapping](https://sonictoollab.com/articles/coord-systems).

*   [Baidu Maps JSAPI 4.0 coordinate systems](https://lbsyun.baidu.com/docs/jsapi?title=jsapi4%2Fguide%2Fconcept%2Fcoord)
*   [AMap JS API 2.0 coordinate conversion](https://lbs.amap.com/api/javascript-api-v2/guide/transform/convertfrom)
*   [RFC 7946 (GeoJSON coordinate reference system)](https://www.rfc-editor.org/rfc/rfc7946.html#section-4)

AI assisted with experiment design, writing and running the local Node.js scripts, and drafting and editing both editions. This article has not been human-reviewed. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[Coord Converter](https://sonictoollab.com/tools/coord-converter)** — Convert coordinates (e.g., Lat/Lon to DMS)

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/bd09-wgs84-roundtrip-residuals). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
