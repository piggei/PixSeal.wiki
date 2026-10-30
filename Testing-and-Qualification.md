# Testing and Qualification

## Build106 — maintenance audit and rebuilt artifacts

[Build106](Build106-Maintenance-and-Build-Consistency) aligns Android metadata, isolates Fyne packaging, validates final APK identity and corrects obsolete GUI descriptions. GUI/service/race and release gates pass; ARM64 test APK and desktop CLIs are rebuilt. Source/package mismatch and interrupted-build checks pass. Qualified Build98 / previous Build93 remain; real-device Android qualification and B/angle recovery are still open.

## Build105 — native Android app

[Build105](Build105-Native-Android-GUI) delivers standalone on-device Go/Fyne create/read workflows, native document pickers, authentication-only output, progress and private-key-free reports. Service/UI/race and inherited source gates pass; the locally signed ARM64 test APK is built and verified. Actual-device and physical Android qualification remain pending. The decoder is unchanged Build98; B/angle remains the next functional recovery target.

## Build104 fixed8 reader — closed exact / not promoted

[Build104](Build104-Fixed-Block-Reader) passes source/exactness/race and all100 public balanced benchmark slots. A new public fixture proves the changed continuation reader executes and produces six ordered candidates. Reader means improve 3.68–8.87%, while complete Generation4 changes -2.08% / -1.93% and Pool8 -2.45% / -4.08%. The predeclared both-stage/both-session/every-pair/allocation gate fails; every sample, pair and control remains visible. Separate measured-binary assembly confirms four inner DCT bounds sites removed, without proving a unique timing cause. No retained/physical campaign or promotion follows. Qualified Build98, previous Build93 and historical Build100 non-promotion remain unchanged.

## Build103 fresh-process preemption control — observability PASS

[Build103](Build103-Preemption-Attribution-Control) preserves pinned runtime sources and replays identical private lossless snapshots through twenty fresh processes in balanced default/diagnostic order. Source/exactness/race/CLI/vet, structural, frozen-core/pilot, serialization/mutation and actual two-condition subprocess tests passed. Both qualified references, all 20 ordered banks and source/corpus/snapshot checks are exact; four separate profiles are retained. Pool changes are -4.46% / -2.61% on mild/angle; all eight pairs and CPU values remain visible. The prospective >=5% both-case/every-pair material-effect criterion is **MIXED/UNSUPPORTED**. An infrastructure-interrupted preparation is preserved separately and excluded entirely. Build98 remains qualified, Build93 previous and Build100 not promoted; no production debug flag or physical/HMAC qualification follows.

## Build102 frozen Gen4 replay — closed observability PASS

[Build102](Build102-Frozen-Gen4-Replay) preserves pinned runtime sources. Both qualified full-bank references, four matching prefix captures and all 20 complete-bank replays passed; source/corpus hashes are stable. Sixteen identical-code timing slots show pool range/mean 3.41% / 7.14%, with apparent A/B signs varying despite identical data. All paired values and four separate CPU profiles are retained, with live process CPU and explicit limits. This establishes measured within-code variation, not a historical cause or new speedup. A research-only preemption-attribution control is proposed from sampled asyncPreempt values; no production flag, Build100 guard revision or promotion follows. Build98 stays qualified.

## Build101 runtime-effects observability — closed PASS

[Build101](Build101-Runtime-Effects-Observability) preserves qualified Build98 and unpromoted Build100 runtime sources. Source/exactness/race/CLI/vet and structural checks passed; all 12 retained executions preserve exact semantics and source/corpus hashes. Eight untouched AB/BA timing runs give Build100 deep means -11.92% / -5.41%, with favorable Gen4 in all four pairs. Four separate instrumented profiles have the opposite Gen4 sign; no unique GC/scheduler cause is established. CPU-class snapshot limits are documented, and no runtime candidate, physical campaign or promotion follows. Build98 stays qualified; the next proposal isolates a frozen Gen4 task replay from upstream context.

## Build100 experimental decision

[Build100](Build100-Ordered-Parallel-Pair-Scoring) passed source/race/CLI/vet, public whole-freeze benchmark and two independent complete retained AB/BA semantic sessions (16 runs). Its positive deep means do not satisfy the separately predeclared unchanged-stage guard: B/angle Gen4 mean is slower in both sessions. It is closed / not promoted. No Build100 nine-photo physical or normal-entry integration PASS is claimed; the current qualified nine-photo evidence remains Build98.

## Current evidence — Build98 closed

[Build98](Build98-Exact-Generation3-Fetch-Extension) is the current qualified smartphone baseline; Build93 is previous. Source/exactness/race, same-session complete-Generation3 benchmark, retained AB/BA and two independent complete nine-photo promotion matrices all passed. The later normal-command integration also passed 9/9; archived checksums and exact semantic equivalence with both promotion runs were verified on 2026-10-23. The source checkout freezes its non-sensitive rows in `docs/qualified-baselines/build98-production-integration.tsv`.

The nine expected outcomes are five marked HMAC/payload successes, three control rejections and B/angle rejection. Integration confirms production wiring; it is not a third promotion-performance sample. No algorithm changed during documentation closure. [Build99](Build99-Qualified-Build98-Pipeline-Profiling) subsequently completed the separate low-overhead timing and CPU-profile passes with exact telemetry, selecting only the next scheduling hypothesis. Build98 remains qualified.

## Historical evidence through Build97

At the Build97 checkpoint Build93 remained qualified and Build97 was not promoted. The available source checkout was reviewed on 2026-10-20. A source-test PASS, public benchmark or two-case paired profile does not establish a complete nine-photo physical PASS.

| Build | Completed gates | Decision |
|---|---|---|
| [93](Build93-Exact-Protected-Residue-Reuse) | Two promotion matrices, each 9/9; later normal-entry-point integration 9/9 | Previous qualified baseline; integration closed 2026-10-16 |
| [94](Build94-Qualified-Build93-Pipeline-Profiling) | Go 1.26.0 source gate, retained timing and separate CPU profiles | Observability-only PASS |
| [95](Build95-Exact-Gen4-Luminance-Plane) | Exactness/race, strong local benchmarks, retained AB/BA semantic equality | Rejected on retained performance; no nine-photo promotion run |
| [96](Build96-Gen4-Retained-Bottleneck-Profiling) | Source gate and four B/angle CPU/memory comparison rows | Observability-only PASS; luminance-plane branch closed |
| [97](Build97-Gen4-Probe-Fetch-Extension) | Source/race, public Gen4 -6.66%, two corrected independent AB/BA semantic PASS runs | Not promoted; no nine-photo promotion run |

Build97's first paired attempt failed because new probe work entered historical continuation4 counters. The correction preserves historical `Fetch*` and adds separate `ProbeFetch*`; the failed attempt is not timing evidence.

Independent corrected run2 regressed B/mild Gen4 by 0.76%; across four B/angle pairs, Gen4 was 0.98% slower by mean paired percentage and 1.27% slower by pooled means. These retained results overrule the positive public microbenchmark for the promotion decision. See [Build97](Build97-Gen4-Probe-Fetch-Extension).

## Gate for a future qualified successor

Any runtime successor must preserve bit-exact/telemetry-exact semantics, pass source/race and public benchmark gates, justify retained performance with contemporaneous comparisons, and complete two independent full Go 1.26.0 nine-photo semantic PASS runs before superseding current qualified Build98. Normal `v4-extract-phone` now uses Build98.

Non-sensitive experimental decisions are frozen in source `docs/qualified-baselines/build95-decision.tsv`, `build96-retained-profile.tsv`, `build97-benchmark-summary.tsv` and `build97-decision.tsv`. Despite the containing directory's name, these candidate/profiling tables are not qualified baselines. Raw logs, corpus images, keys and payloads are not copied to the Wiki.

## Build93 qualified exact protected-residue reuse gate

Build93 is the previous qualified runtime. Its retained historical source/exactness/race gate is:

```bash
make clean
make v4-build93-residue-reuse-test
```

Then run the same-session public Capacity-profile benchmark:

```bash
make v4-build93-residue-reuse-benchmark
```

Qualified-host review is complete: single-candidate speedup is 4.341x and batch8 2.215x with exactness/race PASS. Two independent retained 9/9 physical semantic gates also passed. B/mild executes exactly 696 protected sampling passes for 2,086 derivations in both runs; its mean decode is 11,378.5 ms (-65.99% versus Build92 Build90) and mean deep total 86,808.5 ms (-26.50% versus the Build90 paired reference). Build93 is promoted; Build90 is previous.

Post-promotion consolidation also passed a separate normal-entry-point integration matrix on 2026-10-16: 9/9 exact semantics through `v4-extract-phone`, with `gate_purpose=production-entrypoint-integration`. The historical `v4-build93-phone-physical-test` target exercises the normal command (which now uses Build98) and writes `v4-phone private/build93-production-integration/`. This closes wiring/integration risk and is not a third promotion-performance sample. Non-sensitive evidence is frozen in `docs/qualified-baselines/build93-production-integration.tsv`.

> **Historical Build93 qualification checkpoint.** Promotion is supported by exactness/race PASS, a strongly positive public residue-reuse benchmark, and two independent full 9/9 semantic physical PASS runs. Build90 was the predecessor for that historical promotion; its Build91 paired evidence remains the historical comparison reference.

## Build92 post-promotion profiling gate

Build92 is not a runtime qualification candidate. It keeps Build90 unchanged and separates retained timing from CPU profiling:

```bash
make clean
make v4-build92-qualified-pipeline-test
make v4-build92-qualified-pipeline-profile
```

The profile publishes under exactly `v4-phone private/build92-profile/`. The timing pass uses only existing Build90/Build84 timers; later B/mild and B/angle CPU profiles are diagnostic and their wall time is not promotion evidence. The semantic gate reuses the frozen Build91 deep expectations and reruns the Build90 qualification race regression.

## Build91 paired physical decision profile

Build91 is not a runtime qualification candidate. It hard-gates exact retained B/mild/B/angle semantics for both Build84 and Build90 and records contemporaneous AB/BA timing as decision evidence. That gate is complete and promoted Build90. The output directory remains exactly `v4-phone private/build91-paired-profile/`; archive that real directory name rather than inventing a run-suffixed directory.

## Build90 qualification-parallel gate

Build90 is now qualified. Its source gate proved exact candidate-by-candidate qualification equivalence and passed the targeted race detector; the public Go 1.26.0 benchmark measured 4.283x high-pass and 3.981x early-reject speedup; three independent full nine-photo physical gates were semantic PASS; Build91 contemporaneous paired AB/BA timing supplied the final repeatable performance evidence. Any future successor must meet the same semantic discipline and at least two independent physical PASS runs.

> **Historical Build89 note:** Build89 profiled the then-qualified Build84 runtime and selected Build90 qualification scheduling. Build90 later became qualified and is an earlier baseline; Build98 is current and Build93 previous.

## Build89 profiling gate

```bash
make clean
make v4-build89-full-pipeline-test
make v4-build89-full-pipeline-profile
```

The profile publishes `build89-full-pipeline.tsv`, Markdown summary, metadata and per-case logs under `v4-phone private/build89-profile/`. The nine semantic checks guard against drift; they do not constitute a new qualification because Build89 changes no recovery algorithm.

## Build88 benchmark-first gate

```bash
make v4-build88-direct-rgb-test
make v4-build88-direct-rgb-benchmark
```

Do not run the private corpus unless the complete-reader comparison is stably useful (roughly 2% or better on front/mild/angle with no regression) and BCE/assembly evidence supports the change. If accepted, run two independent `v4-build88-phone-physical-test` gates before any promotion.

## Build87 profiling gate

```bash
make clean
make v4-build87-rgb-luma-bilinear-test
make v4-build87-rgb-luma-bilinear-profile
```

The test proves the public prepared RGB/luminance/bilinear decomposition is bit-exact against the historical sampler and runs inherited regression/CLI/buildinfo/vet checks. The profile uses only public deterministic data and publishes pprof, BCE/inlining and assembly evidence. A later Build88 performance candidate would again require exact semantic gates and, only if benchmark-positive, two independent 9/9 physical runs before promotion.

## Build85 profiling gate — completed

```bash
make clean
make v4-build85-qualified-sampler-test
make v4-build85-qualified-sampler-profile
```

Both gates completed successfully on the qualified host. Build85 remained observability-only and changed no runtime recovery behavior. The promoted Build84 reader measured 1384.6 / 1462.4 / 1441.2 ns/block mean on front/mild/angle; integrated pprof attributed about 18.6% of total CPU samples to the two DCT accumulation statements, while compiler BCE still reported four cosine-table bounds checks. This evidence selected Build86. No Build85 physical rerun was required.

> **Historical Build84 checkpoint:** Build84 was qualified after a stable reader benchmark gain and two independent physical 9/9 semantic PASS runs; Build90 later superseded it after Build91 paired evidence.

## Build84 qualification result

Build84 preserves exact Build76 semantics and changes only continuation4 FoldScore RGB address/bounds-check shape. The qualified-host reader means were 1413.2 / 1408.0 / 1410.0 ns/block on front/mild/angle versus historical 1500.4 / 1514.0 / 1522.2 ns/block. Compiler `check_bce` still reports `IsSliceInBounds`; the gain is empirical, not a claim of complete BCE.

Two independent Go 1.26.0 physical gates passed the complete 9-photo matrix at 748,902 / 746,902 ms, with exact deep counters. The 747,902 ms mean improved on Build76 758,102 ms; Build84 was promoted at that checkpoint and later became the previous qualified baseline when Build90 was promoted.

Qualification artifacts remain private, but source-controlled public timing summaries are included in `docs/qualified-baselines/` in the source tree so future comparisons do not depend on mutable private diagnostic directories.

## Build83 observability-only profiling gate

Build83 is a closed observability checkpoint. It restored Build76 at the time, used only public deterministic benchmark/pprof workloads, and selected RGB/luminance fetch as the next isolated target. Its profiling result led to Build84; it was never itself promotable.

## Build81 closed result

Build81 passed the complete 9/9 semantic gate twice with exact Build76 deep counters, but it was **not promoted**. Full-matrix elapsed was 911,984 and 798,601 ms (855,293 ms mean), versus the Build76 mean 758,102 ms. The exact RGB-product LUT is retained as negative performance evidence, not as a qualification baseline.

## Build80 historical performance gate

Build80 changed only continuation4 FoldScore block sampling and was protected by bit-level block/FoldScore regressions, exact Build55 continuation equality and full Build80-vs-Build76 blind-bank equality. The hardened physical gate preserved semantics but regressed runtime, so Build80 is closed as rejected.

```bash
make v4-build80-phone-luminance-cache-test
make v4-build80-phone-physical-test
```

The historical Build80 gate writes `v4-phone private/build80-diagnostics/build80-phone-luminance-cache.tsv` and `.md`, publishes diagnostics atomically only after 9/9 PASS, and compares elapsed/geometry time with retained Build76 diagnostics when available. Build76 remained qualified at that checkpoint; Build84 and Build90 were later qualified successors, and Build93; Build98 is current.

## Previous qualified smartphone baseline — Build76

Build76 was qualified after two independent retained Go 1.26.0 physical runs passed the complete 9/9 matrix with exact historical semantic counters. Its full-matrix elapsed results were 764,104 and 752,100 ms (758,102 ms mean). Build84 superseded Build76 at that checkpoint, followed by Build90 and Build93, followed by current qualified Build98.

## Research snapshots after Build84

At the Build84 checkpoint, later profiling/optimization snapshots had to preserve Build84 until independently qualified; Build90 and then Build93 subsequently met that requirement. Future candidates must use current qualified Build98 as their authority. Observability-only timing overhead is not itself a promotion criterion.

## Historical qualified milestones

- Build37: scanner recovery
- Build44: deterministic JPEG / smartphone milestone
- Build64: deep-recovery semantic baseline
- Build66: ordered-parallel decode
- Build68: qualification plane reuse
- Build71: ordered generation-four scheduling
- Build73: historical ordered generation-three + generation-four scheduling milestone
- Build75: historical ordered-parallel Build47 basin milestone
- Build76: previous qualified ordered generation-two parallel smartphone baseline
- Build84: earlier qualified exact RGB-fetch/bounds-check smartphone baseline
- Build90: previous qualified ordered-parallel qualification smartphone baseline
- Build93: **current** qualified exact protected-residue reuse smartphone baseline


## Build74 completed observability gate

Build74 is closed as a 9/9 semantic-equivalence PASS. It remains non-promotable and supplied the evidence for Build75.

```bash
make clean
make v4-build74-phone-freeze-profile-test
make v4-build74-phone-physical-test
```

Diagnostics are written to `v4-phone private/build74-diagnostics/build74-phone-freeze-profile.tsv` and `.md`. Fine-grained timing is diagnostic only; Build76 remained authoritative at that historical checkpoint.


## Build75 candidate gate

Build75 must preserve the exact Build73 9/9 semantic matrix and Build64/66/68 logical counters while changing only physical scheduling of the frozen Build47 basin task stream.

```bash
make clean
make v4-build75-phone-basin-parallel-test
make v4-build75-phone-physical-test
```

Diagnostics are written to `v4-phone private/build75-diagnostics/build75-phone-basin-parallel.tsv` and `.md`. The gate compares total/geometry time with retained Build73 and freeze/basin time with retained Build74. Build73 remained authoritative until Build75 performance was reproduced independently.

## Build76 gate

```bash
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

The Build76 gate compares against the retained Build75 timing reference and requires the exact historical deep telemetry. Two independent Build76 runs passed and qualified Build76 at that checkpoint; Build84 later superseded it. The finalized gate publishes diagnostics atomically only after the full 9/9 PASS.


## Build77 profiling gate

```bash
make v4-build77-phone-gen4-profile-test
make v4-build77-phone-physical-test
```

The gate requires the exact qualified nine-photo semantics. It writes `build77-phone-gen4-profile.tsv` and `.md` atomically only after a full PASS. Fine-grained timing is diagnostic only; Build76 remained qualified at that historical checkpoint.
## Build78 profiling gate

```bash
make v4-build78-phone-continuation4-profile-test
make v4-build78-phone-physical-test
```

Build78 must preserve the exact nine-photo Build76 semantics. It is profiling-only and cannot be promoted from timing. Diagnostics are published atomically after PASS.



## Build79 profiling gate

```bash
make clean
make v4-build79-phone-foldscore-profile-test
make v4-build79-phone-physical-test
```

Build79 must preserve the exact qualified Build76 nine-photo semantics. It is observability-only and cannot be promoted from timing. Exact counters cover every continuation4 FoldScore call; a deterministic 1/64 public-index sample measures authoritative projective block-read time, and post-result replay separates `mapPoint`, bilinear luminance sampling and DCT accumulation. Diagnostics are staged and published atomically only after a complete 9/9 PASS.


### Build93 qualification result

Build93 exact protected-residue reuse passed the qualified Go 1.26.0 public benchmark (**4.341x** single candidate, **2.215x** batch8), targeted race gate and two independent retained 9/9 physical semantic gates. It is now the previous qualified smartphone baseline. Normal `v4-extract-phone` uses Build98; the explicit Build93 command remains available for pinned requalification.
