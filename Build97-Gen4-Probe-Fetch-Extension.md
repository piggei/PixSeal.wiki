# Build97 — Gen4 Probe-Fetch Extension

**Final decision: exact / not promoted.** Public source/race/benchmark gates and two independent corrected retained AB/BA semantic gates passed. Performance failed the predeclared repeatability requirement, so no nine-photo promotion campaign was run. Build93 remains qualified.

## Changed scope

[Build96](Build96-Gen4-Retained-Bottleneck-Profiling) exposed generic-reader cost in single4/pair4. Build97 reuses the qualified Build84 exact RGB/FoldScore reader only in those two Generation4 probe stages. Continuation4 already uses Build84 and remains unchanged. No image-sized memory is added; earlier generations, freeze, qualification, protected decode and deterministic commit order remain unchanged.

## Qualified-host public benchmark

Five-sample Go 1.26.0/i3-13100T means:

| Workload | Historical ms/op | Build97 ms/op | Reduction |
|---|---:|---:|---:|
| Single probe | 3.492 | 3.325 | 4.76% |
| Pair stencil | 24.357 | 22.970 | 5.69% |
| Complete Generation4 | 28.314 | 26.427 | 6.66% |

Complete-generation allocation counts remained 3/op (6,552 B/op). The public result authorized retained comparison only.

## First retained attempt and telemetry correction

The first attempt correctly stopped on B/mild because new single4/pair4 work contaminated the historical continuation4 `Fetch*` counters. Recovery authenticated and the geometry/decode counters matched, but FoldScores/block reads changed from `16,496 / 21,114,880` to `41,776 / 53,473,280`.

The correction preserves historical `Fetch*` as continuation4-only and adds separate `ProbeFetch*` counters. Expected historical counters were not weakened or adjusted after execution. The failed partial run contributes no performance evidence.

## Corrected retained decision

Two independent complete AB/BA runs passed exact B/mild/B/angle semantics after the correction. Performance was not stable enough:

- In independent run2, B/mild Gen4 means changed from `17,649` to `17,783.5` ms, a **0.76% regression**.
- Across four B/angle pairs, Gen4 was **0.98% slower** by mean paired percentage and **1.27% slower** by the ratio of pooled means.
- B/mild total improved only 0.71% by mean paired percentage while geometry regressed 0.46%; B/angle total was effectively neutral.

The positive public benchmark did not transfer consistently to the retained pipeline. Build97 is closed as negative performance evidence. Any later optimization must start from qualified Build93 and a separately justified measured target.

## Reproduction and evidence

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-paired-profile
```

Source-checkout references are `docs/V4_BUILD97_GEN4_PROBE_FETCH_EXTENSION.md`, `docs/qualified-baselines/build97-benchmark-summary.tsv` and `docs/qualified-baselines/build97-decision.tsv`. `report_build_97_paired_profile.txt` records the failed telemetry attempt; `report_build_97_paired_profile_r1.txt` and `report_build_97_paired_profile_r2.txt` record the corrected PASS runs. Raw paired artifacts remain private.
