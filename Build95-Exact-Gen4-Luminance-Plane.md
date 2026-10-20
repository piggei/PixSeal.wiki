# Build95 — Exact Gen4 Luminance Plane

**Final decision: rejected / not promoted.** Exactness and race gates passed, but the retained performance gain was insufficient or sensitive to execution order. No complete nine-photo Build95 promotion gate was run. Build93 remains qualified.

## Hypothesis and scope

[Build94](Build94-Qualified-Build93-Pipeline-Profiling) identified the continuation4 reader as a large B/angle CPU cost. Build95 precomputes the historical `float64` RGB-to-luminance expression once immediately before Generation4 and reuses the immutable plane only inside continuation4 FoldScore projective reads.

Projective mapping, bounds/clamps, bilinear interpolation and DCT arithmetic retain their historical order. Freeze, prefix1, generations 2/3, single4/pair4, bank order, Build90 qualification and Build93 protected decode remain unchanged. Geometry uses public structure/pilot only; key, payload, ECC and HMAC cannot select the plane, fallback or geometry.

The retained `3464 × 4600` work image requires **127,475,200 additional bytes (121.57 MiB)**. A 128 MiB cap based only on public image dimensions selects the unchanged Build84 fallback for over-cap or invalid inputs.

## Test results

The qualified Go 1.26.0 source/exactness/race gates passed, including exact luminance, block, FoldScore, continuation, Generation4 and complete blind-bank comparisons. Public local benchmarks showed roughly twice the reader speed and roughly 40% faster continuation, which justified a retained AB/BA comparison.

Each retained pair reused the same decoded work image; cycle 2 reversed execution order. All rows preserved exact semantic outcomes and counters. Times below are milliseconds.

| Case | Order | Build93 total | Build95 total | Build93 Gen4 | Build95 Gen4 |
|---|---|---:|---:|---:|---:|
| B/mild | 93 → 95 | 88,387 | 87,318 | 18,953 | 18,482 |
| B/mild | 95 → 93 | 91,651 | 91,750 | 19,472 | 19,464 |
| B/angle | 93 → 95 | 201,461 | 187,966 | 119,302 | 110,123 |
| B/angle | 95 → 93 | 196,427 | 195,336 | 119,394 | 118,287 |

B/mild was effectively neutral; B/angle improved mainly in one ordering. The retained evidence did not justify the extra image-sized allocation. [Build96](Build96-Gen4-Retained-Bottleneck-Profiling) then measured why the local benchmark gain did not transfer to the retained eight-worker workload.

## Reproduction and evidence

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-gen4-luminance-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-gen4-luminance-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-paired-profile
```

`v4-extract-phone-build95` remains a reproducibility command; normal `v4-extract-phone` uses Build93. The source-checkout decision is frozen in `docs/qualified-baselines/build95-decision.tsv`, with method in `docs/V4_BUILD95_EXACT_GEN4_LUMINANCE_PLANE.md` and retained console evidence in `report_build_95_benchmark.txt` / `report_build_95_paired_profile.txt`. Benchmark and paired artifacts remain under the private `build95-benchmark/` and `build95-paired-profile/` directories.
