# Build88 — exact direct RGB loads / dominating BCE

> **Status: exact / benchmark-strongly-negative / non-promoted.** Build88 passed exactness but regressed the qualified-host reader benchmark by about 8–11% and never entered the private physical gate. Build93 is now the current qualified smartphone baseline; Build90 is previous.

Build87 completed the qualified RGB/luminance/bilinear compiler profile on the Go 1.26.0 i3-13100T host. The Build84 reader averaged about **1394.8 / 1374.8 / 1402.6 ns/block** on front/mild/angle. The prepared angle-like four-pixel slice-fetch stage averaged about **236.9 ns/block**. Compiler BCE output showed **eight `IsSliceInBounds` checks** on the four `rgb[index:index+3]` expressions: two per pixel slice.

Build88 tests one narrow source-shape change only. Each qualified Build84 three-byte pixel slice is replaced with one explicit bounds proof on `index+2` followed by direct scalar R/G/B byte loads:

```go
_ = rgb[index+2]
r, g, b := rgb[index], rgb[index+1], rgb[index+2]
```

The RGB-to-luminance formula, bilinear interpolation, DCT multiplication and accumulation order, mapPoint, geometry search, frozen bank ordering, qualification and protected-data decode remain exact Build84 behavior. Build88 uses no `unsafe`, LUT, cache, FMA, arithmetic reassociation, luminance plane or coordinate recurrence.

## Qualified-host result

The Go 1.26.0 i3-13100T exactness gate passed, but the same-session performance gate failed decisively. Five-run Build84/Build88 means were **1415.4/1529.2 ns** front, **1434.0/1593.8 ns** mild and **1450.8/1611.8 ns** angle. Build88 is therefore about **8.0% / 11.1% / 11.1% slower**. The isolated prepared fetch also failed to improve: 255.68 ns for the Build84 slice form versus 257.46 ns for direct scalar loads. No private physical Build88 run is justified.

**Decision:** keep Build84 qualified, close Build88, and move to Build89 full-pipeline profiling.

## Gates before private photos

Build88 must first pass:

- `math.Float64bits` block-reader equality against Build84, including borders/failure cases;
- FoldScore bit equality;
- continuation4 state/evaluation equality;
- complete blind-bank equality and exact workload telemetry;
- CLI/buildinfo/version and `go vet` checks;
- same-session Build84-vs-Build88 reader benchmarks on front/mild/angle;
- BCE/inlining plus objdump review showing what Go 1.26.0 actually generated.

The target region is only a small fraction of the whole reader, so the previous 5% reader threshold is not appropriate. The private corpus should be run only if Build88 shows a **stable useful whole-reader gain, roughly 2% or better on all three geometries with no regression**, together with credible compiler evidence.

## Commands

```bash
make clean
make v4-build88-direct-rgb-test
make v4-build88-direct-rgb-benchmark
```

Only after benchmark acceptance:

```bash
make V4_PHONE_BUILD88_DIAGNOSTIC_DIR='v4-phone private/build88-diagnostics1' \
  v4-build88-phone-physical-test
```

If Build88 fails the benchmark-first gate, keep Build84 qualified and close the exact-portable projective-reader micro-optimization line rather than forcing another source rewrite.
