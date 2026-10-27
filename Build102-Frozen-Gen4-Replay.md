# Build102 — frozen Gen4 replay observability PASS

**Closed, 2026-10-27. Qualified Build98 / previous Build93 unchanged; Build100 closed / not promoted.**

The study splits the unchanged bank at its original Gen3→Gen4 barrier. Both qualified Build98 full-bank references match frozen counters. Build98 and Build100 prefixes produce identical task order, exact proposal/geometry bits and raster bytes: 593 / 1,902 tasks on B/mild / B/angle. **All 20 replays preserve the entire ordered qualified banks of 937 / 6,198 candidates**, the frozen tasks/raster, and every non-timing counter. Source/exactness/race/CLI/vet, structural/mutation/CPU-parser and frozen-core/pilot gates passed; all source/corpus hashes stayed fixed.

Each case uses one shared capture for eight identical-code/data timing slots (`A B B A | B A A B`), then two separate CPU-profile slots. A/B are measurement labels, not different runtime variants. No prefix work occurs between detached replays. Explicit GC and cooldown occur outside timing; live Linux user/system CPU uses getconf CLK_TCK=100 (10 ms resolution).

| case | pool mean ms | min–max ms | range / mean | population CV | apparent B/A mean change |
|---|---:|---:|---:|---:|---:|
| B/mild | 20,616.750 | 20,304–21,008 | 3.414699% | 0.993298% | -1.157366% |
| B/angle | 129,304.875 | 126,041–135,269 | 7.136622% | 2.687507% | +0.533301% |

All eight paired values are retained. Mild pair differences are -2.064441%, -1.238853%, +1.065390%, -2.346725%; angle +1.026650%, -0.123458%, -0.343457%, +1.628050%. Signs change even with identical code/data. The complete-session range is distinct from adjacent paired differences and is not a confidence bound for historical experiments. These are two blocks in one process per case, not independent host-session replication; no slow sample is discarded.

Live total process CPU/wall ranges 7.794–7.887 / 7.831–7.895 CPU-s per wall second on eight workers. Mild completes no GC cycle during timing; angle completes two in every timing replay. Observed pauses alone do not explain seconds of variation; concurrent GC, cache locality, frequency and thermal state are not uniquely attributed or controlled.

Four separate profiles are excluded from the timing statistics. The unchanged readers dominate; pprof also assigns 5.39–7.66% flat samples to `runtime.asyncPreempt`. Sample attribution does not prove removable overhead. The next bounded proposal is a separately launched research-only preemption-attribution control, with exact replay gates, live CPU, balanced orders and hard timeouts. Go's diagnostic `asyncpreemptoff=1` can delay GC/scheduling; it is not recommended for production and is not enabled by Build102. No Build103 is implemented.

The source freezes four public tables under `docs/qualified-baselines/`: `build102-captures.tsv`, `build102-replays.tsv`, `build102-placebo-pairs.tsv` and `build102-variation-summary.tsv`. Total `process_cpu_ms` is explicitly derived as user + system. Private raw evidence/profile binary stays excluded from public commits; `build102-evidence.sha256` freezes the private archive and public tables. Full methods/limits are in `docs/V4_BUILD102_FROZEN_GEN4_REPLAY.md`.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build102-frozen-gen4-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build102-frozen-gen4-profile
```

**Decision:** observability PASS. This is full-bank equivalence, not a payload/HMAC or nine-photo physical requalification. No new runtime, production setting, historical guard revision or promotion follows. Build98 remains qualified. See [Build101](Build101-Runtime-Effects-Observability) and [Roadmap](Roadmap).
