# Build96 — Gen4 Retained Bottleneck Profiling

**Status: completed observability-only PASS.** Build96 compares unchanged qualified Build93 with rejected Build95 to explain why the luminance-plane microbenchmark gain did not transfer. It changes no recovery algorithm and cannot become a runtime baseline.

## Method

Only retained B/angle is used: it is dominated by geometry/Generation4 and performs no protected decode. Two same-session cycles reverse order: Build93 → Build95, then Build95 → Build93. Every deep execution receives its own CPU profile and memory/GC snapshots, alongside Gen4 wall/worker time, task distribution and luminance-plane preparation/allocation.

Every row passes the frozen semantic gate: REJECT, `334,857` geometry evaluations, `6,198` frozen/qualification evaluations, zero qualified candidates, `118,004` continuation FoldScores and `151,045,120` block reads (`149,370,664` successful / `1,674,456` failed).

## Retained result

Reader CPU is cumulative CPU-seconds; Gen4 wall and cumulative worker times are milliseconds. These runs are diagnostic CPU-profile executions, not independent nine-photo qualification runs.

| Cycle | Variant | Gen4 wall ms | Gen4 worker ms | Reader CPU-s | Additional plane bytes |
|---|---|---:|---:|---:|---:|
| 1: 93 → 95 | Build93 | 132,283 | 1,056,358 | 508.29 | 0 |
| 1: 93 → 95 | Build95 | 140,949 | 1,125,437 | 486.96 | 127,475,200 |
| 2: 95 → 93 | Build95 | 128,962 | 1,030,158 | 445.24 | 127,475,200 |
| 2: 95 → 93 | Build93 | 130,469 | 1,040,776 | 497.92 | 0 |

The retained reader CPU reduction is much smaller than the local benchmark implied. Gen4 wall time regresses in cycle 1 and improves only 1.16% in cycle 2, while the additional 121.57 MiB allocation remains. The luminance-plane branch stays closed.

The same profiles locate roughly 399 CPU-s of generic luminance sampling in the qualified single4/pair4 stages. This selected [Build97](Build97-Gen4-Probe-Fetch-Extension): reuse the existing Build84 exact reader in those probes, with zero image-sized additional memory.

## Reproduction and evidence

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build96-gen4-retained-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build96-gen4-retained-profile
```

Artifacts publish atomically under `v4-phone private/build96-profile/`; failed staging is preserved separately. Source-checkout references are `docs/V4_BUILD96_GEN4_RETAINED_BOTTLENECK_PROFILE.md`, `docs/qualified-baselines/build96-retained-profile.tsv`, `report_build_96_source_go126.txt` and `report_build_96_profile.txt`. The completed result is also interpreted in the Build97 source document.
