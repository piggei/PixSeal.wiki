# Build100 — ordered-parallel pair scoring, not promoted

**Closed / not promoted, 2026-10-23. Current qualified baseline Build98; previous Build93.**

The candidate computes the six fixed public proposal-pair scores in parallel, stores results by original pair index and commits before unchanged stable ranking. Geometry, arithmetic, thresholds, complete-bank freeze, Gen3/4 kernels, qualification and protected decode remain unchanged. No image-sized allocation is added; normal `v4-extract-phone` remains Build98.

Source/exactness/race/CLI/vet passed. The public whole-freeze benchmark improved 48.43% with five-sample separation. Two independent complete AB/BA sessions preserved exact semantics in all 16 retained executions.

| session | case | deep mean reduction | freeze mean reduction | unchanged Gen4 mean change |
|---|---|---:|---:|---:|
| r1 | B/mild | 11.45% | 42.52% | +1.37% |
| r1 | B/angle | 1.31% | 36.94% | +3.82% |
| r2 | B/mild | 15.20% | 41.63% | -10.26% |
| r2 | B/angle | 4.15% | 39.72% | +1.28% |

Positive Gen4 change means slower. Favorable overall means are retained as positive evidence. The predeclared independent-replication guard still fails because B/angle Gen4 is slower on both session means. Build100 therefore closes without promotion, without any Build100 physical 9/9 campaign and without normal-command rewiring. No functional or arithmetic regression was found; wall timing does not prove the cause of the additional stage cost.

Non-sensitive source evidence is frozen in `docs/qualified-baselines/build100-benchmark-summary.tsv`, `build100-paired-summary.tsv` and `build100-decision.tsv`. Raw logs, archives, images, keys and payloads remain private. A later observability-only comparison should investigate CPU/worker, heap/GC and scheduling effects before another runtime change.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-paired-profile
```

`v4-extract-phone-build100` pins the unqualified experiment for reproducibility. Use fresh output directories for additional measurements. The prepared physical harness does not constitute a physical PASS and is deferred by this decision. See [Build98](Build98-Exact-Generation3-Fetch-Extension), [Build99](Build99-Qualified-Build98-Pipeline-Profiling) and [Roadmap](Roadmap).
