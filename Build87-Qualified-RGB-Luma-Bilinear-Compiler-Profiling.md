# Build87 — qualified RGB/luminance/bilinear compiler profiling

> **Status: observability-only.** Build84 remained the qualified smartphone baseline at that checkpoint; Build93 is now the current qualified smartphone baseline; Build90 is previous. Build86 is closed exact / benchmark-negative / non-promoted.

Build86 passed exactness but failed its benchmark-first performance gate on the qualified Go 1.26.0 i3-13100T host. Same-session five-run means were Build84 1348.4 / 1380.8 / 1425.4 ns/block versus Build86 1382.4 / 1513.0 / 1435.6 ns/block for front/mild/angle, while isolated DCT accumulation regressed from 65.588 to 71.166 ns/block. No private physical run was justified.

Build87 therefore restores the active deep runtime to **qualified Build84** and changes no recovery algorithm. It measures the remaining exact RGB fetch -> RGB-to-luminance -> bilinear interpolation path before any Build88 candidate is selected.

## Public deterministic profile

Build87 reuses the public Build83 1632x1632 synthetic RGB fixture and fixed front/mild/angle-like homographies. No private photo, secret key, payload, ECC/HMAC outcome, expected message or oracle geometry selects work.

Repeated block-granularity benchmarks measure:

- complete qualified Build84 reader on front/mild/angle;
- four three-byte pixel-slice fetches + byte loads;
- four exact RGB-to-luminance conversions per sample;
- horizontal bilinear `top`/`bottom` interpolation;
- final vertical bilinear interpolation;
- combined prepared fetch + luminance + bilinear path.

Prepared samples are verified bit-for-bit against the historical luminance sampler before timing.

## CPU/compiler evidence

The profile target also preserves a long CPU pprof, pprof top, line-level reader attribution, Go 1.26.0 BCE/inlining output, complete objdump of `experimentalV4PhoneBuild84ReadProjectiveBlockValue`, and an assembly subset for the RGB/luminance/bilinear source lines.

## Commands

```bash
make clean
make v4-build87-rgb-luma-bilinear-test
make v4-build87-rgb-luma-bilinear-profile
```

Expected output:

```text
v4-phone private/build87-profile/
```

No Build87 physical qualification is required because the runtime remains exactly Build84.

## Decision rule

Open Build88 only if the qualified-host profile identifies one narrow exact-portable source/assembly opportunity with plausible complete-reader benefit. Do not introduce `unsafe`, FMA/reassociation, new cache/LUT layers, precomputed luminance planes, geometry pruning or secret-guided selection. If no credible target emerges, keep Build84 qualified rather than forcing another micro-optimization.

## Qualified-host result

Build87 completed with profiling gate PASS on Go 1.26.0 / i3-13100T. Five-run qualified Build84 reader means were approximately **1394.8 / 1374.8 / 1402.6 ns/block** for front/mild/angle. Prepared angle-like stage means were approximately **236.9 ns/block** for four pixel slices, **337.3 ns/block** for four RGB-to-luminance conversions, **144.8 ns/block** horizontal bilinear, **131.3 ns/block** vertical bilinear, and **514.6 ns/block** for combined prepared fetch+luminance+bilinear.

The decisive compiler result is eight `IsSliceInBounds` checks across the four qualified Build84 `rgb[index:index+3]` expressions. This selects [[Build88 Exact Direct RGB / Dominating BCE|Build88-Exact-Direct-RGB-Dominating-BCE]] as a benchmark-first exact candidate. Build84 remained qualified at that checkpoint; Build90 was later qualified and is now the previous baseline; Build93 is current.
