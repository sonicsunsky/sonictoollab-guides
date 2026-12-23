---
title: "Debug Double WGS-84 to GCJ-02 Conversion"
canonical_url: "https://sonictoollab.com/articles/debug-double-gcj02-conversion"
date_published: "2026-12-14"
date_modified: "2026-12-14"
category: "geospatial"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/coord-converter"
---

# Debug Double WGS-84 to GCJ-02 Conversion

A map marker can be hundreds of metres off because raw WGS-84 reached a GCJ-02 map, or because an already converted point was treated as WGS-84 and shifted again. Reproduce both failures with a synthetic point, then trace the handoff between your app and the map SDK.

## Replay a skipped and a repeated conversion

1.  Open the [Coordinate Converter](https://sonictoollab.com/tools/coord-converter). Select WGS-84 and enter longitude `104.075000` and latitude `30.665000` in the named fields. Record the GCJ-02 and BD-09 results. For this exercise, the map expects GCJ-02 and the once-converted pair serves as the local reference.
2.  Enter the resulting GCJ-02 pair back into the named fields. Set the source to GCJ-02 and check that the GCJ-02 result passes through unchanged. Then change the source to WGS-84 while keeping the same numbers. The new GCJ-02 result is what happens when the converted point gets the wrong label and passes through the forward transform again.

The table lists longitude first. The converter copies text with latitude first. Use the named fields to keep an axis swap out of this experiment.

## The same distance can hide opposite shifts

On 2026-12-14, Node.js 24.21.0 ran the converter’s transformation functions and result calculation from the checkout. The table records the six-decimal results. Distances use a spherical Earth model with a 6,371 km radius, measured from the once-converted GCJ-02 pair and rounded to the nearest metre.

<table><thead><tr><th scope="col">Pair sent to the GCJ-02 consumer</th><th scope="col">Longitude, latitude</th><th scope="col">Metres from local reference</th></tr></thead><tbody><tr><th scope="row">Skipped conversion</th><td><code>104.075000, 30.665000</code></td><td>360</td></tr><tr><th scope="row">Converted once or passed through as GCJ-02</th><td><code>104.077523, 30.662593</code></td><td>0</td></tr><tr><th scope="row">Relabelled GCJ-02 as WGS-84 and converted again</th><td><code>104.080049, 30.660188</code></td><td>360</td></tr><tr><th scope="row">Passed the BD-09 output</th><td><code>104.084056, 30.668473</code></td><td>904</td></tr></tbody></table>

Both the skipped and repeated conversions are about 360 m from the reference in this fixture. The skipped pair is northwest of it and the repeated pair is southeast. Passing BD-09 gives another valid-looking pair, about 904 m away. These directions and distances describe this fixture. In a real trace, compare both components and their declared coordinate system, then find the stage that changed them.

Repeat the first step with longitude 12.250000 and latitude 47.250000. The local rectangular guard skips the WGS-84 to GCJ-02 transform, so the two pairs are identical. A source-label bug can be invisible on this control. Keep a fixture that actually changes alongside it in your regression test.

## Find the extra transform at the SDK handoff

1.  Trace the same synthetic point at three boundaries: application input, after application conversion, and just before creating the marker. At each boundary record longitude, latitude, and the declared system. If the SDK converts the point, also inspect the source type passed to it and the result returned by its callback.
2.  Give one stage responsibility for the WGS-84 to GCJ-02 conversion. For example, AMap JS API 2.0 documents AMap.convertFrom with source type gps for raw GPS coordinates and returns AMap coordinates. If the application has already converted the point for that consumer, check whether downstream code still labels it gps. For Baidu, check the SDK’s input configuration first. Baidu Maps JSAPI 4.0 defaults to BD-09 and also documents a global GCJ-02 setting.
3.  For the same GCJ-02 consumer, test a WGS-84 input that should trigger one transform and a GCJ-02 input that should pass through. Assert the outgoing system, the transform call count, and the expected pair. Use a known control point in the target SDK separately when you need to validate actual map placement.

Verification covered the local converter’s numeric output and branching. The rectangular guard and distances describe the local implementation and fixture. Provider coverage and actual marker placement require separate checks in the target SDK.

## Primary references and writing disclosure

*   [AMap JS API 2.0 coordinate conversion](https://lbs.amap.com/api/javascript-api-v2/guide/transform/convertfrom)
*   [Baidu Maps JSAPI 4.0 coordinate systems](https://lbsyun.baidu.com/docs/jsapi?title=jsapi4%2Fguide%2Fconcept%2Fcoord)

AI assisted with test design, drafting, and bilingual editing. The coordinates in the table come from this local run. [Editorial policy](https://sonictoollab.com/editorial-policy)

---

## Try the Online Tools Mentioned in This Guide

- **[Coord Converter](https://sonictoollab.com/tools/coord-converter)** — Convert coordinates (e.g., Lat/Lon to DMS)

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/debug-double-gcj02-conversion). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
