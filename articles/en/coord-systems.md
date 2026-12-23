---
title: "Coordinate Systems for Web Mapping"
canonical_url: "https://sonictoollab.com/articles/coord-systems"
date_published: "2026-05-06"
date_modified: "2026-12-09"
category: "geospatial"
locale: "en"
tools:
  - "https://sonictoollab.com/tools/coord-converter"
  - "https://sonictoollab.com/tools/location"
---

# Coordinate Systems for Web Mapping

## Numeric experiment: round-trip residuals and the rectangular boundary

These records come from actual runs on 2026-11-02. We created the synthetic samples and release them under CC0; they contain no real personal records. Download the same input, keep the settings, and compare your own output.

These numbers execute the conversion functions from the tool source. Inputs are numeric test points, not surveyed or basemap-verified positions. JSON arrays use \[longitude, latitude\]; the table below follows the tool’s copied latitude, longitude format.

<table><thead><tr><th>WGS-84 input: latitude, longitude</th><th>GCJ-02</th><th>BD-09</th><th>Returned WGS-84</th></tr></thead><tbody><tr><td>39.909187, 116.397451</td><td>39.910591, 116.403695</td><td>39.916930, 116.410067</td><td>39.909187, 116.397451</td></tr><tr><td>51.507400, -0.127600</td><td>51.507400, -0.127600</td><td>51.513419, -0.121242</td><td>51.507400, -0.127600</td></tr><tr><td>0.829300, 72.004000</td><td>0.830563, 72.007709</td><td>0.836761, 72.014197</td><td>0.829289, 72.003993</td></tr><tr><td>0.829299, 72.004000</td><td>0.829299, 72.004000</td><td>0.835510, 72.010487</td><td>0.829299, 72.004000</td></tr></tbody></table>

To reproduce the Beijing numeric point, select WGS-84, latitude 39.909187 and longitude 116.397451. The GCJ-02 output is 39.910591, 116.403695. Feeding that six-decimal result back as GCJ-02 displays the original six decimals, but the unrounded residual is +0.000000017° longitude and −0.000000110° latitude. Equal display values do not establish zero error.

The boundary case exposes a limitation: longitude 72.004, latitude 0.829300 is included by the rectangular check, while latitude 0.829299 is not transformed. The former returns residuals of approximately −0.000007294° longitude and −0.000010535° latitude. This is an implementation boundary and approximation effect: the rectangle is not a national boundary and the residual is not error against an authoritative map.

The London test stays unchanged in the WGS-84 ↔ GCJ-02 path. The current GCJ-02 → BD-09 function does not use that bounds check and still generates an offset BD-09 number. Do not generalize “unchanged outside the bounds” to every direction or treat the output as proof of overseas basemap compatibility.

1.  Keep the original coordinates, source system and conversion direction; never overwrite the only original column.
2.  Test ordinary, boundary and out-of-bounds points separately, retaining inputs and outputs.
3.  For a map product, separately verify the full pipeline with the provider’s official SDK/documentation and known control points; this experiment does not replace that step.

[Download full numbers, directions and residuals](https://sonictoollab.com/examples/editorial-2026-11-02/coordinate-cases.json)

[Download run provenance, byte counts and SHA-256 hashes](https://sonictoollab.com/examples/editorial-2026-11-02/results.json) · [License and reproduction notes](https://sonictoollab.com/examples/editorial-2026-11-02/README.txt)

A coordinate pair is incomplete without its coordinate reference and source. The same longitude and latitude can land in different places when GPS data, a GCJ-02 basemap, and Baidu's BD-09 ecosystem are mixed.

## 1\. WGS-84: The Global Standard

WGS 84 is the reference system associated with GPS. Browser geolocation usually returns latitude and longitude values that application developers treat as WGS-84 coordinates, but the API also reports an accuracy radius. Decimal precision is not the same as measured accuracy: six decimal places do not make a noisy phone fix centimeter-accurate.

## 2\. The China Problem: GCJ-02 and BD-09

GCJ-02 is commonly used by Chinese map services, while Baidu uses BD-09 on top of that ecosystem. Plotting coordinates from one system on tiles from another produces a visible offset. Provider documentation and applicable mapping rules—not a generic blog statement—should determine the coordinate system used in a production integration.

Furthermore, Baidu Maps uses its own system, BD-09, which adds another layer of complexity.

## 3\. The Conversion Solution

The [Coordinate Converter](https://sonictoollab.com/tools/coord-converter) implements browser-side conversions between all three labels. Its WGS-84/GCJ-02 functions apply an approximate public-domain-style formula inside a rectangular “China” bounds check; outside that box the values are returned unchanged. GCJ-02/BD-09 uses the familiar trigonometric offset formula. Results are displayed to six decimal places.

*   **WGS-84 → GCJ-02 → BD-09:** the BD value is derived through GCJ-02.
*   **GCJ-02 → WGS-84:** an approximate inverse, not a surveyed ground truth.
*   **BD-09 → GCJ-02 → WGS-84:** each transformation can introduce rounding and approximation error.

### 🗺️ Developer Note

Store the original numeric pair together with an explicit field such as `coordinateSystem: "wgs84"`, plus source and accuracy when available. Convert at a clearly documented boundary. Never overwrite the only source value with an approximate conversion.

## 4\. Test the Whole Map Pipeline

1.  Use control points whose expected positions are known in the chosen provider.
2.  Test a mainland point, a point outside the converter's bounds, and coordinates near the boundary.
3.  Verify latitude/longitude order: this tool accepts separate fields and copies output as `latitude, longitude`.
4.  Round-trip a point and record the residual error; do not expect exact equality.
5.  Confirm the map SDK, search API, stored data, and exported files all use the declared system.

## What the local conversion actually did

Run the test on public sample coordinates, with device location turned off. Select WGS-84 as the input type and put the first number from each row in the longitude field. The interface displays latitude first when you copy a result. The table below deliberately uses longitude first throughout so that the columns can be fed directly to a GeoJSON point after the reference-system check. Keep the original input beside each derived result to make the test repeatable.

<table><caption>WGS-84 to GCJ-02 and back through the current converter's calculation. Coordinate columns show six decimal places. Distances use the unrounded values and a spherical Earth model.</caption><thead><tr><th scope="col">Input, longitude / latitude</th><th scope="col">GCJ-02 output, longitude / latitude</th><th scope="col">Forward shift</th><th scope="col">Round-trip residual</th></tr></thead><tbody><tr><td>116.397451, 39.909187</td><td>116.403695, 39.910591</td><td>554.932 m</td><td>0.073 m</td></tr><tr><td>121.473700, 31.230400</td><td>121.478223, 31.228458</td><td>481.247 m</td><td>2.075 m</td></tr><tr><td>−0.127600, 51.507200</td><td>−0.127600, 51.507200</td><td>0.000 m</td><td>0.000 m</td></tr><tr><td>137.834690, 35.000000</td><td>137.839683, 34.999594</td><td>457.017 m</td><td>457.017 m</td></tr><tr><td>137.834710, 35.000000</td><td>137.834710, 35.000000</td><td>0.000 m</td><td>0.000 m</td></tr></tbody></table>

The first two rows exercise the same functions at different locations. The Beijing input returned a small residual, while the Shanghai input returned roughly two metres. A round-trip residual compares a calculated return value to its own input. It cannot tell you where the marker should appear on a particular provider map. Record the residual separately from the deviation measured against a known reference in the target provider. These samples use a local implementation and no live provider conversion service.

The last two rows isolate a useful failure. Their source longitudes straddle the implementation's east edge of 137.8347 degrees at the same latitude. The point just inside the rectangle takes the forward transform and lands outside the rectangle. The inverse sees its input outside and returns it unchanged. As a result, the round-trip error is as large as the forward shift. The point just outside skips the transform in both directions. These are synthetic edge probes for the formula guard. They do not locate an administrative boundary or define a provider's area of coverage.

The outside point also makes a useful second check because the WGS-84 to GCJ-02 shortcut and the GCJ-02 to BD-09 trigonometric stage are separate functions. For that point the first stage returns the exact input, while the second stage still calculates a different pair. Treat an unchanged result as evidence about the branch that ran. Look up the output coordinate type for the exact SDK and its region before handing either pair to a map renderer.

## Catch axis swaps before looking for an offset

Use a record with named `latitude` and `longitude` fields at the import boundary. Browser geolocation exposes these as separate properties. GeoJSON positions use longitude first, and the browser converter's clipboard convention uses latitude first. For the Beijing sample, the swapped latitude would be greater than 90 degrees, so a range check catches the mistake. For a record with the values 31 and 42, both interpretations pass the range check. Require an explicit order in the source contract and confirm at least one expected location in the batch.

Distinguish a change of reference system from a change of units. An integer-looking pair in the hundreds of thousands may contain projected eastings and northings. Reordering those values or dividing them by a constant is insufficient. For exports consumed as GeoJSON, [RFC 7946](https://www.rfc-editor.org/rfc/rfc7946.html#section-4) specifies WGS 84 geographic coordinates. Keep provider-specific GCJ-02 or BD-09 results in explicitly labeled columns and export an independently validated WGS 84 geometry to GeoJSON. Baidu's documentation also distinguishes BD09LL angular coordinates from BD09MC projected coordinates, with different meanings for the two numbers.

For a quick check on the exported file, decode the first record as the downstream consumer will read it. Compare its order and reference system with the named fields in the source row. Then check a second record for which the swapped values are still legal. A file can be syntactically correct and still deliver every point to the wrong hemisphere or city. A map overlay is helpful only after both the reference and the order are established.

## Replay the distance check on your own machine

Run `node coordinate-check.mjs` from the [open coordinate-check script](https://github.com/sonicsunsky/sonictoollab-local-benchmarks/blob/main/coordinate-check.mjs) to recalculate the forward shifts and residuals in the table using stored unrounded samples. To check the copy format from the converter, run `node coordinate-check.mjs --order=lat-lon "39.909187,116.397451" "39.910591,116.403695"`. The distance differs slightly because the clipboard values are rounded. The CLI measures two points and validates their angle ranges. It requires an explicit axis order and never tries to guess the reference system.

Keep production diagnostics in three columns: raw source pair and its declared type, pair actually sent to the map, and the result compared against a trusted control point. Record the endpoint, region, and configuration with the comparison so a future SDK change can be investigated without guessing. Follow [AMap's source type requirements](https://lbs.amap.com/api/javascript-api-v2/guide/transform/convertfrom) and the [Baidu coordinate reference](https://lbsyun.baidu.com/skins/MySkin/resources/iframs/coordinate.html) for integrations that use those services. A provider may already convert incoming coordinates if an option is set, so confirm that option before adding a conversion in your own code.

## Conclusion

Conversion can align a known source with a known map provider, but it cannot repair an inaccurate GPS fix or replace authoritative geospatial processing. Preserve provenance, label the system, and verify against the actual basemap.

---

## Try the Online Tools Mentioned in This Guide

- **[Coord Converter](https://sonictoollab.com/tools/coord-converter)** — Convert coordinates (e.g., Lat/Lon to DMS)
- **[Location](https://sonictoollab.com/tools/location)**

> Originally published with reproducible examples at [SonicToolLab](https://sonictoollab.com/articles/coord-systems). Explore 50+ privacy-first local browser utilities and optional AI studios at [sonictoollab.com](https://sonictoollab.com).
