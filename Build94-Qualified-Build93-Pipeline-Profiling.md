# Build94 — Qualified Build93 Pipeline Profiling

**Status: completed observability-only PASS, 2026-10-16.** Build94 profiles the unchanged, qualified Build93 runtime. It does not introduce a new recovery algorithm or qualify a new baseline.

## Method and retained invariants

The qualified Go 1.26.0/i3-13100T run separates a low-overhead timing pass from later B/mild and B/angle CPU profiles. Profiled wall times are diagnostic and are not substituted for the timing rows below. Geometry generation, ordered qualification and protected-residue reuse remain unchanged.

B/mild retains `79,259` geometry evaluations, `937` frozen candidates, `1,872` qualification evaluations, `935` qualified candidates, `691` logical decodes and `2,120,047` logical list frames. Physical/speculative decodes remain `696/5`, with `696` protected sampling passes, `2,086` profile derivations and authenticated payload PASS. B/angle retains `334,857` geometry evaluations, `6,198` frozen/qualification evaluations, zero qualified candidates and expected REJECT.

## Low-overhead timing result

All times are milliseconds; geometry includes freeze and generation stages.

| Case | Deep total | Geometry | Freeze | Gen3 | Gen4 | Qualification | Decode |
|---|---:|---:|---:|---:|---:|---:|---:|
| B/mild | 80,152 | 57,175 | 21,768 | 9,906 | 17,463 | 12,511 | 10,251 |
| B/angle | 178,627 | 176,938 | 20,536 | 36,072 | 106,635 | 1,453 | 0 |

Geometry accounts for 71.33% of B/mild and 99.05% of B/angle deep wall time. All major geometry pools already use eight workers on the eight-logical-CPU host.

## CPU attribution and decision

The separate B/angle profile sampled 1,384.63 CPU-s. Generation4 accounts for 920.46 CPU-s cumulative (66.48%); continuation4 accounts for 459.29 CPU-s and the qualified Build84 continuation reader for 456.30 CPU-s (32.95%). Qualification accounts for only 10.06 CPU-s. B/mild sampled 513.24 CPU-s, with 135.96 CPU-s in Generation4 and 51.60 CPU-s in the Build84 reader.

This selected [Build95 Exact Gen4 Luminance Plane](Build95-Exact-Gen4-Luminance-Plane), a bounded attempt to amortize repeated RGB-to-luminance conversion. The later Build95 and [Build96 retained profile](Build96-Gen4-Retained-Bottleneck-Profiling) closed that branch without promotion. Other measured stage costs remain available in the source profile for future research.

## Reproduction and evidence

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build94-qualified-pipeline-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build94-qualified-pipeline-profile
```

The profile publishes atomically under `v4-phone private/build94-profile/`. Source-checkout references are `docs/V4_BUILD94_QUALIFIED_BUILD93_PIPELINE_PROFILE.md`, `docs/qualified-baselines/build94-profile-summary.tsv`, `report_build_94_source_go126.txt` and `report_build_94_profile.txt`. Raw profiles, binaries, logs and corpus images stay outside the Wiki.
