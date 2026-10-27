# Build101 — runtime-effects observability PASS

**Closed, 2026-10-27. Observability only. Qualified baseline Build98; previous Build93. Build100 stays closed / not promoted.**

Build101 observes both unchanged pinned paths. Source/exactness/race/CLI/vet, frozen-core/pilot and structural-copy gates passed. All 12 retained executions preserve complete non-timing recovery telemetry, payload and successful extraction info, plus frozen inherited and Gen3 expectations. Source/corpus hashes stayed fixed; all four profiles and 26 stage rows are retained privately.

Eight untouched-API timing runs use full AB/BA ordering on B/mild and B/angle. Their exact means are:

| case | Build98 deep ms | Build100 deep ms | deep change | freeze change | Gen4 change |
|---|---:|---:|---:|---:|---:|
| B/mild | 84,566.5 | 74,486.0 | -11.92% | -39.03% | -1.35% |
| B/angle | 187,536.5 | 177,391.5 | -5.41% | -37.68% | -2.21% |

Negative change means faster. Gen4 is favorable in all four timing pairs; the historical adverse B/angle mean is not reproduced in this untouched timing session.

Four separate attribution runs use test-only source-checked copies with stage CPU labels and heap/GC/runtime scheduler snapshots. They retain the opposite Gen4 sign: candidate wall +1.99% / +3.36% and sampled CPU +1.74% / +2.91% on B/mild / B/angle. These instrumented runs are excluded from speed decisions. Neither pass is discarded.

CPU remains concentrated in unchanged projective readers. Gen4 allocations are nearly identical within each case; worker occupancy is about 0.991 / 0.998, with approximately 7.85–7.91 sampled CPU-s per wall second on eight workers. B/mild completes no GC cycle during Gen4; B/angle completes one in each variant. The B/angle candidate's smaller pause (0.349 versus 2.508 ms) does not alone explain seconds of extra wall time. A single profile pair and process-wide scheduler histogram deltas establish no unique GC/scheduler cause. Frequency, thermal state and cache locality were not measured and are not asserted as causes.

Qualified Go 1.26.0 CPU-class metrics copy the last STW snapshot; zero deltas between updates do not mean idle CPU. The study uses stage-labelled sampled CPU for live attribution. Heap snapshots are not peak memory; process-wide deltas include the profiler. Raw evidence and private images/keys/payloads remain excluded from source control.

The source repository freezes `build101-runs.tsv`, `build101-stages.tsv`, `build101-timing-pairs.tsv`, `build101-timing-means.tsv` and `build101-gen4-attribution.tsv` under `docs/qualified-baselines/`, plus `build101-evidence.sha256`. The complete methods and limits are in `docs/V4_BUILD101_RUNTIME_EFFECTS_OBSERVABILITY.md`.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build101-runtime-effects-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build101-runtime-effects-profile
```

**Decision:** close the observability gate. No new runtime candidate, physical gate or promotion follows; Build100's historical guard is unchanged. The next bounded proposal replays an identical frozen Gen4 task vector in balanced orders to isolate upstream context; it is not an implemented Build102. See [Build100](Build100-Ordered-Parallel-Pair-Scoring) and [Roadmap](Roadmap).
