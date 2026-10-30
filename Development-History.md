# Development History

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

## Build100 — pair scoring, closed without promotion

The public whole-freeze benchmark improved 48.43%; source/race and both complete retained AB/BA sessions passed exact semantics in 16 runs. Deep means improved on both cases, but the independent unchanged-stage guard failed: B/angle Gen4 remained slower by +3.82% / +1.28% on the two session means. Build100 is not promoted and no physical gate ran. Build98 remains qualified. See [Build100](Build100-Ordered-Parallel-Pair-Scoring).

## Build99 — observability only over qualified Build98

After Build98 documentation closure, Build99 adds separate low-overhead timing and CPU-profile harnesses around unchanged Build98. Exact inherited telemetry and the additive Generation3 counters are gated on every private pass. The qualified-host source and all timing/CPU passes completed PASS on 2026-10-23. Deep totals are 83,618 / 187,601 ms. Review selected bounded ordered-parallel six-pair proposal scoring as the next candidate; no runtime implementation or promotion is included. See [Build99](Build99-Qualified-Build98-Pipeline-Profiling).

## Build98 — qualified Generation3 fetch; integration closed

Build98 reuses the qualified Build84 exact reader throughout Generation3 with zero image-sized memory. The qualified-host complete-Generation3 benchmark improved 9.40%; retained Build93/Build98 AB/BA preserved exact semantics and improved that phase in all four pairs. Two independent nine-photo promotion matrices passed 9/9. Build98 supersedes Build93; normal `v4-extract-phone` uses the retained Build98 implementation and its separate integration also passed 9/9. Archived integration checksums and semantic rows were verified for documentation closure on 2026-10-23. See [Build98](Build98-Exact-Generation3-Fetch-Extension).

## Build97 — exact Gen4 probe fetch, closed without promotion

The qualified public complete-Gen4 benchmark improved 6.66%. The first retained attempt correctly failed on contaminated continuation telemetry; new probe work was separated into `ProbeFetch*` without relaxing the historical counter gate. Two corrected independent AB/BA runs then passed exact semantics, but the performance criterion failed: independent run2 B/mild Gen4 regressed 0.76%, while B/angle Gen4 across four pairs regressed 0.98% by mean paired percentage / 1.27% by pooled means. Build97 was not promoted and did not proceed to a nine-photo promotion gate. See [Build97](Build97-Gen4-Probe-Fetch-Extension).

## Build96 — retained bottleneck profile, completed PASS

Build96 profiled unchanged Build93 versus rejected Build95 in B/angle AB/BA order with per-run CPU, worker and memory/GC accounting. All four rows preserved exact rejection semantics. The luminance-plane reader's retained CPU gain was much smaller than its microbenchmark gain, and Gen4 wall regressed in one cycle. That closed the plane branch and exposed a separate generic-reader cost in single4/pair4, selecting Build97. See [Build96](Build96-Gen4-Retained-Bottleneck-Profiling).

## Build95 — exact luminance plane, rejected

Build95 prepared one exact immutable luminance plane for continuation4 only, with a 128 MiB public-dimension cap and historical-reader fallback. Exactness/race and local benchmarks passed, but retained AB/BA results were neutral on B/mild and order-sensitive on B/angle, while the retained plane required 127,475,200 extra bytes. The candidate was rejected without nine-photo promotion tests. See [Build95](Build95-Exact-Gen4-Luminance-Plane).

## Build94 — qualified Build93 profile, completed 2026-10-16

Build94 kept the qualified runtime unchanged and separated low-overhead stage timing from CPU profiles. B/mild measured 80,152 ms deep total / 57,175 geometry / 17,463 Gen4 / 10,251 decode; B/angle measured 178,627 ms deep / 176,938 geometry / 106,635 Gen4 with no decode. B/angle Gen4 consumed 66.48% sampled CPU and its continuation reader 32.95%, selecting Build95. Source/profile gates and frozen semantics passed. See [Build94](Build94-Qualified-Build93-Pipeline-Profiling).

## Build93 — production-entry-point integration closed, 2026-10-16

After promotion, the normal command and explicit Build93 alias were consolidated onto the retained qualified implementation. A separate Go 1.26.0 source gate and normal-command nine-photo matrix passed exact semantics. Metadata recorded `entrypoint=v4-extract-phone` and `gate_purpose=production-entrypoint-integration`; the result closes integration risk without adding another promotion-performance sample.

## Build93 — qualified exact protected-residue reuse

Build92 identified repeated protected projective sampling as the dominant B/mild decode cost. Build93 samples residues once per already-qualified physical candidate and reuses them across Robust/Balanced/Capacity derivations without changing geometry, Build90 qualification, candidate/profile order, ECC/Hamming, whitening/HMAC or wire format. Qualified Go 1.26.0 exactness/race and benchmark gates passed (4.341x single, 2.215x batch8). Two independent retained 9/9 matrices then passed exact semantics. B/mild run1/run2 deep totals were 97,913 / 75,704 ms and decode 12,878 / 9,879 ms, with 696 sampling passes / 2,086 derivations in both runs. Build93 is promoted as current; Build90 becomes previous.

## Build93 — selection from Build92 (historical checkpoint)

Build92 completed on the qualified Go 1.26.0 host and selected protected-residue reuse from a 33,460 ms B/mild decode stage dominated by repeated projective sampling. Build93 was opened benchmark-first while Build90 remained qualified; the later benchmark and two retained physical gates passed and the section above records the final promotion. See [Build93 Exact Protected Residue Reuse](Build93-Exact-Protected-Residue-Reuse).

## Build92 — qualified Build90 post-promotion pipeline profiling

At the Build92 checkpoint Build90 was the current qualified smartphone baseline, so the project re-measured the promoted pipeline before opening another optimization; Build93 later superseded it. Build92 changed no runtime algorithm. Its qualified-host timing/CPU profile passed with frozen Build91 semantics and selected Build93 exact protected-residue reuse. Build92 is closed observability-only evidence and cannot be promoted. See [Build92 Qualified Build90 Pipeline Profiling](Build92-Qualified-Build90-Pipeline-Profiling).

## Build90 promotion / Build91 paired decision

Build89 identified serial qualification as the largest B/mild deep stage. Build90 parallelized only qualification over the already-frozen bank with ordered commit and passed public benchmark/race plus three full semantic physical gates. Build91 then removed cross-day timing ambiguity with contemporaneous AB/BA Build84-vs-Build90 pairs. B/mild improved 29.89% deep-total with 4.286x faster qualification; B/angle improved 4.00% with 4.866x faster qualification. At the Build91 checkpoint Build90 was promoted over Build84; Build93 later superseded Build90.

## Build91 — contemporaneous Build84/Build90 physical A/B

Build91 harness correction: the retained acquisition directory is canonicalized to an absolute path before the `go test ./watermark` process so package-working-directory resolution cannot hide the existing private corpus.

Build90 passed its public Go 1.26.0 benchmark/race gate (4.283x high-pass, 3.981x early-reject) and three retained 9/9 semantic physical gates. Runs 1 and 3 reproduced B/mild qualification at 14.013/14.314 s and B/angle at 1.515/1.569 s, but unchanged geometry timing drift and one broad host-degraded run prevented a clean cross-day promotion comparison. Build91 is observability-only: it measures Build84 and Build90 on the same in-memory work image in AB/BA order to isolate code effect from host drift.

## Build90 — ordered-parallel qualification candidate

Build89 completed the unchanged Build84 full-pipeline profile with 9/9 semantic equivalence. B/mild qualification measured 61,193 ms (40.93% of deep recovery), exceeding geometry and decode. Build90 therefore parallelizes only frozen-bank public-pilot qualification with index-stable results and ordered commit. Build84 remained qualified pending benchmark review and, if warranted, two independent physical runs; Build90 later passed those gates and was promoted after Build91 paired evidence.

## Build89 — full qualified Build84 pipeline profiling

Build88 passed exactness but regressed the reader by ~8–11%, so the project returns to Build84 and profiles complete deep-stage wall cost before selecting any Build90 optimization.

## Build88 — exact direct RGB / dominating BCE candidate

Build87 completed with profiling PASS on the qualified Go 1.26.0 host. Build84 reader means were about 1394.8 / 1374.8 / 1402.6 ns/block and compiler evidence retained eight `IsSliceInBounds` checks around the four RGB slices. Build88 tests one exact-portable rewrite only: an explicit `index+2` bounds proof followed by direct R/G/B loads. Build84 remained qualified at that checkpoint; Build88 was benchmark-first and later closed benchmark-negative without a physical gate. See [Build88 Exact Direct RGB / Dominating BCE](Build88-Exact-Direct-RGB-Dominating-BCE).


## Build87 — qualified RGB/luminance/bilinear profiling

Build86 passed exactness but regressed the qualified-host benchmark: Build86 means 1382.4 / 1513.0 / 1435.6 ns/block versus Build84 1348.4 / 1380.8 / 1425.4 on front/mild/angle, and the isolated DCT kernel regressed by ~8.5%. No physical gate was run. Build87 restores Build84 as the active deep runtime and performs only public deterministic RGB/luminance/bilinear profiling with pprof, BCE/inlining and assembly capture. Build84 remained the qualified baseline at that checkpoint; Build90 was later qualified and is now the previous baseline; Build93 is current. See [Build87 Qualified RGB/Luma/Bilinear Compiler Profiling](Build87-Qualified-RGB-Luma-Bilinear-Compiler-Profiling).

## Build86 — exact DCT table hoist / BCE experiment — closed negative

Build85 selected one exact DCT-table-hoist transformation. Build86 passed exactness but the qualified-host benchmark regressed: front +2.5%, mild +9.6%, angle +0.7%, and isolated DCT +8.5%. It did not enter the private physical corpus and is not promoted. Build84 remained the qualified baseline at that checkpoint; Build90 was later qualified and is now the previous baseline; Build93 is current. See [Build86 Exact DCT Table Hoist](Build86-Exact-DCT-Table-Hoist).

## Build85 — qualified Build84 sampler post-promotion profiling

Build85 changed no runtime algorithm. Its source gate and public deterministic profiling gate both passed on the qualified host. The fresh Build84 profile showed the two DCT accumulation statements at about 18.6% of integrated CPU samples and exposed four remaining cosine-table BCE checks, selecting Build86 as the next narrow candidate. No Build85 physical rerun was required because the runtime remained exactly Build84.

> **Historical Build84 checkpoint:** Build84 became qualified after two independent Go 1.26.0 9/9 physical PASS runs. Build90 later became qualified after Build91 paired evidence and is now previous; Build93 is current.

## Build84 — qualified exact RGB fetch / bounds-check baseline

Build83 profiling attributed 72.33% cumulative CPU to luminance sampling and selected RGB fetch/address structure as the next isolated target. Build84 preserved exact continuation4 arithmetic while hoisting row/x byte offsets and using exact three-byte pixel slices. On the qualified host the public reader benchmark improved 5.81% front, 7.00% mild and 7.37% angle. Two independent physical matrices then passed exact 9/9 semantics at 748,902 / 746,902 ms (747,902 ms mean) versus Build76 758,102 ms. B/mild and B/angle deep counters/workload remained exact. Build84 superseded Build76 at that checkpoint; Build90 later became qualified and is now previous; Build93 is current. See [Build84 Exact RGB Fetch / Bounds Check Reduction](Build84-Exact-RGB-Fetch-Bounds-Check-Reduction).

## Build83 — projective sampler CPU profiling

Build82 closed as semantic PASS x2 / non-promoted: exact workload on both runs, but 933,537 / 729,213 ms full matrices (831,375 ms mean) versus 758,102 ms Build76 mean. Build83 restores Build76 as the active deep runtime and adds only a public deterministic benchmark/pprof harness for the historical projective reader and its map/luminance/DCT components.

## Build82 — specialized exact inline block sampler candidate

After Build81 closed as exact semantic PASS but non-promoted, Go 1.26.0 compiler diagnostics confirmed that `samplePlaneLuminance` (cost 348), `homography.mapPoint` (88), and `readProjectiveBlockValue` (263) all exceed the inline budget 80. Build82 tests one narrower hypothesis: a specialized continuation4 projective block reader manually incorporates only the exact historical luminance sampler body while preserving the `mapPoint` call and every floating-point operation order. No LUT/cache/fallback or geometry/protected-data semantic change is allowed.

## Build81 — exact luminance LUT, semantic PASS / non-promoted

Build81 replaced only the three RGB-to-luminance products inside continuation4 FoldScore with exact 256-entry `float64` product tables. Two independent Go 1.26.0 physical runs passed the complete 9/9 semantic matrix and preserved B/mild `79259 / 937 / 935 / 691 / 2120047` plus B/angle `334857 / 6198 / 0` exactly. Performance did not reproduce a gain: full-matrix elapsed was 911,984 and 798,601 ms (855,293 ms mean) versus the Build76 mean 758,102 ms. Build81 was therefore not promoted.

## Build80 — exact local luminance cache, rejected

Build79 passed exact 9/9 semantics and measured authoritative projective block reads at 97.20% of sampled B/mild FoldScore time and 97.47% on B/angle. Build80 kept qualified Build76 ordering and all protected-data semantics frozen while replacing only continuation4 block luminance sampling with an exact bounded local cache. Exact semantic tests and the hardened physical gate passed, but full-matrix runtime regressed to 806,849 ms versus the 758,102 ms Build76 mean; Build80 was rejected.

## Build79 — FoldScore kernel profiling

Build78 passed the retained Go 1.26.0 9/9 semantic-equivalence matrix and showed that FoldScore consumes essentially all continuation4 worker time: 67,777 / 67,832 ms on B/mild (99.92%) and 500,211 / 500,652 ms on B/angle (99.91%). Build79 preserves the complete qualified Build76 recovery and profiles only continuation4 FoldScore internals. Exact counters cover every call; a deterministic 1/64 public-index sample times authoritative projective block reads, then replays one successful block after the authoritative score to separate homography mapping, bilinear luminance sampling and DCT accumulation. Build79 is observability-only and non-promotable from timing. See [Build79 FoldScore Kernel Profiling](Build79-FoldScore-Kernel-Profiling).

## Build77 — generation-four internal-cost profiling

## Build78 — continuation4 internal profiling

Build77 passed the retained 9/9 matrix and showed that gen4 scheduling is already saturated while continuation4 dominates B/angle gen4 worker time. Build78 preserves Build76 semantics and instruments only the existing Build55 continuation loop to separate score work from rejects, non-improving probes and retained states.


Build77 is observability-only over the qualified Build76 baseline. It preserves the exact Build76 task stream and ordered commits, while decomposing existing generation-four work into `single4`, `pair4` and `continuation4` worker time/evaluation counts. Build76 remains the qualified baseline. See [Build77 Generation-Four Internal-Cost Profiling](Build77-Generation4-Internal-Cost-Profiling).

## Build76 — qualified ordered generation-two baseline

Two independent retained Go 1.26.0 nine-photo runs passed exact semantics. Full-matrix elapsed was 764,104 and 752,100 ms (758,102 ms mean) versus Build75 836,722.5 ms mean. B/mild remains `79259 / 937 / 935 / 691 / 2120047`, physical decode 696, speculative 5, HMAC/payload PASS; B/angle remains `334857 / 6198 / 0`, REJECT. Build76 was promoted as the current qualified smartphone baseline at that checkpoint and was later superseded by Build84. A later interrupted invocation exposed non-atomic diagnostic publication; the finalized gate stages outputs and publishes only after a full PASS. See [Build76 Ordered Generation-Two Parallel](Build76-Ordered-Generation2-Parallel).

## Build73 — qualified ordered generation-three parallel baseline

Build72 passed the retained Go 1.26.0 9/9 semantic gate and measured the late third prefix generation as the new critical region: `pair3 + continuation3 + sibling3` contribute 66.5% of cumulative prefix worker time on `B/angle` and 46.0% on `B/mild`, rising to 73.6% and 57.4% inside their deterministic dominant prefix seeds. Build73 preserves the same search but freezes after `sibling2`, processes independent generation-three subtrees with one bounded pool, commits by original task index and then reuses the qualified Build71 generation-four pool. Two independent retained Go 1.26.0 physical runs later passed exact 9/9 semantic equivalence. Full-matrix elapsed was 1,014,434 / 1,047,729 ms versus retained Build71 1,263,623 ms; Build73 was promoted at that checkpoint and was later superseded by Build75. See [Build73 Ordered Generation-Three Parallel](Build73-Ordered-Generation3-Parallel).

## Build72 — prefix-stage profiling snapshot

Build71 qualification leaves the prefix through `sibling3` as the measured geometry critical path, especially on `B/angle`. Build72 makes no scheduling or algorithm change: it times fourteen existing public-only prefix stages, aggregates stage work across all seeds, and records the deterministic maximum-evaluation prefix seed genealogy. Build71 remained the qualified smartphone baseline at that checkpoint; later baselines superseded it and Build93 is current. See [Build72 Prefix Stage Profiling](Build72-Prefix-Stage-Profiling).

## Build71 — qualified ordered generation-four parallel baseline

Two independent retained Go 1.26.0 physical runs pass the complete 9/9 matrix with exact Build68 semantics. Full-matrix elapsed is 1,233,478 and 1,263,623 ms versus the retained Build68 reference 1,902,847 ms; `B/angle` averages ~2.120x faster and `B/mild` ~1.292x faster. Build71 is promoted as the current qualified smartphone baseline. See [Build71 Ordered Generation-Four Parallel](Build71-Ordered-Generation4-Parallel).

## Build70 — dominant-seed genealogy profiling snapshot

Build69's qualified-host gate passed semantic equivalence and showed that one seed branch consumes almost the entire seed-parallel critical path. Build70 keeps Build68 qualified semantics frozen and adds only dominant-seed identity plus per-generation evaluation/state telemetry. Build68 remained the qualified smartphone baseline at that checkpoint; later baselines superseded it and Build93 is current.

## Build69 — geometry-generation profiling snapshot

Build68 was promoted after two independent Go 1.26.0 physical runs reproduced exact semantics and the qualification-plane speedup. Build69 keeps Build68 as the qualified smartphone baseline and adds observability only around the remaining blind geometry cost: initial geometry plane preparation, Build47 freeze, parallel seed wall/worker time, and per-seed duration/evaluation/bank ranges. Its private nine-photo run is a profiling/equivalence gate, not a promotion gate. See [Build69 Geometry Generation Profiling](Build69-Geometry-Generation-Profiling).

## Build68 — qualified qualification pixel-plane reuse baseline

Build67 completed the retained physical profile with exact semantic equivalence. B/mild spent 307583 ms in qualification versus 35828 ms in ordered decode wall, while only 5 candidates were speculative and list/Hamming/HMAC worker time was 7061 ms. Inspection showed repeated `newPixelPlane(img)` work inside the historical full-pilot detector. Build68 adds a separate plane-consuming detector and qualifier that reuse the already-built post-freeze raster without changing score arithmetic, thresholds, bank order, Build66 batching or HMAC semantics. Two independent Go 1.26.0 physical gates then passed exact semantics; B/mild qualification fell to 58374 / 64253 ms and Build68 was promoted as the current qualified smartphone baseline. See [Build68 Qualification Plane Reuse](Build68-Qualification-Plane-Reuse).

## Build67 — deep-recovery profiling snapshot

Build67 starts from the qualified Build66 smartphone path and changes observability only. It preserves exact Build64/65/66 logical semantics while measuring geometry, pixel-plane preparation, qualification and decode wall time, physical versus logical decode/list work, speculative winning-batch work, and summed protected-margin sampling versus list/Hamming/HMAC worker time. At that checkpoint Build66 remained the qualified baseline; the Build67 host profile selected the first Build68 implementation optimization. See [Build67 Deep Recovery Profiling](Build67-Deep-Recovery-Profiling).

## Build66 — deterministic ordered-parallel decode qualified baseline

Build66 preserves the exact Build64 recovery semantics and the Build65 seed-stable bank while evaluating already-qualified protected-data candidates in bounded ordered batches. The complete same-host gate reproduced every semantic counter and outcome; B/mild improved 1.522x and the full matrix improved 8.3%. Build66 became the qualified ordered-parallel smartphone milestone and was later superseded by Build68. See [Build66 Ordered Parallel Decode](Build66-Ordered-Parallel-Decode).

## Build64 — qualified deep phone recovery baseline

Build63 produced the first blind HMAC-authenticated B/mild state: 937 final continuation states, 935 qualified and one authenticated; B/angle produced 6198 states with none qualified. Build64 stops the optimizer-only diagnostic expansion and promotes the exact Build63-derived search family only as an additive final fallback. The complete retained nine-photo physical gate passes under Go 1.26.0: controls reject, historical Build44 PASS cases remain on their old paths, B/mild authenticates through Build64 and B/angle remains rejected. Build64 supersedes Build44 as the qualified smartphone baseline.

## Build63 — post-fourth-pair continuation

Build62 closes B/mild as `fourth-pair-qualified-gain`: 492 fourth-pair states, 491 qualified, 0 HMAC; the best qualified target state reaches 24.056 px from its exact 25.641 px parent. B/angle freezes 3746 fourth-pair states with 0 qualified and 0 HMAC. Build63 reproduces the full Build62 bank and continues every retained fourth-pair state with bounded 1px proposal-only coordinate descent while preserving all accepted intermediates. Qualification, HMAC and oracle remain after the complete geometry freeze. Build44 remains the production baseline.

## Build61 — post-third-pair continuation sibling stencil

Build60 closes B/mild as `third-pair-continuation-qualified-gain`: 406 continuation states, 397 qualified, 0 HMAC, best qualified 25.150 px. B/angle target remains not triggered, but 2/1467 non-target continuation states pass qualification around 5665 px and remain unauthenticated. Build61 reproduces the full Build60 bank and evaluates every independent +/-1 px sibling from every continuation state against the identical parent, with complete freeze before qualification/HMAC and explicit whole-bank leakage reporting. Build44 remains the production baseline.

## Build60 — post-third-pair continuation

Build59 closes B/mild as `third-pair-qualified-gain`: 180 third-pair states, 175 qualified, 0 HMAC; target candidate 10 reaches 25.407 px from its exact 27.071 px Build58 sibling parent. B/angle target remains not triggered and its full third-pair bank contains no qualified state. Build60 reproduces the complete Build59 blind bank and continues every retained third-pair state with bounded 1 px proposal-only coordinate descent, retaining every accepted intermediate before qualification/HMAC. Build44 remains the production baseline.

## Build59 — third pair escape from proposal-local Build58 siblings

Build58 closes B/mild as `second-pair-sibling-qualified-gain`: 275 frozen sibling states, 271 qualified, 0 HMAC; target candidate 10 reaches 26.149 px from the exact 26.968 px parent while proposal also rises. B/angle freezes 542 sibling states with 0 qualified. Build59 probes one-coordinate locality for every frozen Build58 sibling and applies the bounded pair stencil only at proposal-local states. Qualification/HMAC and oracle remain after the freeze barrier.

## Build58 — sibling stencil after second-pair continuation

Build57 closes B/mild as `second-pair-continuation-qualified-gain`: 154 target continuation states, 147 qualified, 0 HMAC, best qualified oracle error 26.968 px. Build58 reproduces that blind bank and evaluates all 16 independent +/-1 px siblings from every retained continuation state against the same parent before qualification/HMAC. At this research checkpoint, Build44 was the qualified production baseline. See [Build58 Second-Pair Sibling Stencil](Build58-Second-Pair-Sibling-Stencil).


## Build57 — continuation after the second pair escape

The qualification-host Build56 artifact confirms `sibling-pair-qualified-gain` on B/mild: target candidate 10 retains 65 second-pair states and second-pair rank 2 improves proposal `0.266832 -> 0.273793`, reduces post-hoc oracle error `29.778 -> 28.514 px`, remains qualified and does not authenticate. Full-bank counts are 68 / 51 / 0 frozen-qualified-authenticated second-pair states for B/mild and 176 / 0 / 0 for B/angle; the B/angle target remains not triggered.

Build57 reproduces every retained Build56 second-pair state and continues it with bounded 1 px proposal-only coordinate descent, retaining every accepted intermediate. Geometry is frozen before qualification/HMAC and SIFT/reference remains post-hoc. Build57 is research-only; At this research checkpoint, Build44 was the qualified production baseline. See [Build57 Second-Pair Continuation](Build57-Second-Pair-Continuation).

## Build56 — second pair escape from proposal-local siblings

The qualified Build55 host artifact closes B/mild as `sibling-qualified-gain`: target candidate 10 retains 91 proposal-improving siblings and reaches a qualified 29.778 px state from the 30.539 px continuation parent while proposal improves `0.257772 -> 0.266832`; HMAC remains false. B/angle remains `sibling-not-triggered`. A deterministic post-hoc probe shows that this sibling is a complete one-coordinate local maximum at +/-1 px, yet five proposal-improving coupled pair moves remain; one retained probe reaches about 28.514 px and remains qualified.

The qualification-host Build56 artifact confirms the hypothesis: target B/mild retains 65 second-pair states and the best qualified state reaches 28.514 px while proposal rises to 0.273793; HMAC remains false. Complete-bank second-pair counts are 68 / 51 / 0 frozen-qualified-authenticated on B/mild and 176 / 0 / 0 on B/angle. Build56 is research-only; At this research checkpoint, Build44 was the latest qualified production milestone. See [Build56 Sibling Pair Escape](Build56-Sibling-Pair-Escape).

## Build55 — continuation sibling stencil

The qualified Build54 host run closes B/mild as `continuation-qualified-gain`: 34 continuation states are retained and a qualified intermediate reaches 30.539 px, but HMAC remains false; B/angle is `continuation-not-triggered`. Build55 keeps the proposal score and Build44 production path frozen and evaluates all 16 independent +/-1 px siblings from every retained Build54 continuation parent. Every sibling starts from the same frozen parent, eliminating Gauss-Seidel coordinate-order dependence.

The qualified Go 1.26.0 Build55 host artifact confirms the hypothesis: B/mild target candidate 10 retains 91 proposal-improving siblings and reaches a held-out-qualified 29.778 px sibling while proposal improves `0.257772 -> 0.266832`; HMAC remains false. B/angle remains `sibling-not-triggered`. Across the complete blind banks, B/mild freezes 93 siblings (76 qualified, 0 authenticated) and B/angle freezes 106 (0 qualified, 0 authenticated). At this research checkpoint, Build44 was the qualified production baseline.

See [Build55 Continuation Sibling Stencil](Build55-Continuation-Sibling-Stencil).

## Build54 — post-pair continuation

Build53 qualification confirms four qualified pair escapes on B/mild, best post-hoc 31.842 px, with no HMAC; B/angle target does not trigger. Build54 keeps Build53 frozen and continues every retained pair state with bounded proposal-only 1 px coordinate descent while retaining every accepted intermediate. The qualified host run retains 34 B/mild continuation states and reaches a qualified 30.539 px intermediate without HMAC; B/angle remains `continuation-not-triggered`. At this research checkpoint, Build44 was the qualified production baseline.


This page gives a navigable overview of PixSeal's major technical milestones. The source repository keeps the full changelog, detailed history, results, and append-only research log.

## v0.1.0

Initial robust-steganography implementation and first release line.

## v0.2.0 — stable digital baseline

Format v3 became the stable interoperability baseline, with adaptive profiles, authenticated framing, bounded digital geometry recovery, and a broad digital qualification suite.

## v0.3.0 builds 1–22 — physical observability research on v3

This sequence explored local lattice estimation, bounded projective diagnostics, phase refinement, photometric views, reliability decoding, spatial stability, smooth phase fields, blind structural observers, global discrete unwrap, held-out cross-fit, multi-partition stability, and independent cycle anchors.

The cumulative evidence showed that Format-v3 public structure was not sufficiently discriminative for safe absolute-cycle selection on the physical negative control. Build22 closed that research branch rather than adding another threshold/voting layer.

## Build23 — v3 closure and v4 foundation

Format v3 was frozen. Format-v4 pilot development moved into an isolated branch.

## Builds24–30 — public-pilot geometry research

The project established pilot search, image-channel behavior, known-geometry sampling, blind geometry proposals, unknown placement, joint affine/projective recovery, and finally locked the pilot candidate identity.

## Build31 — authenticated Format-v4 frame

The first real v4 encoder/frame arrived without replacing v3 defaults.

## Build32 — corpus governance

The active digital corpus was explicitly frozen by manifest and hash rather than discovered from arbitrary directory contents.

## Builds33–35 — projective recovery and public API

MQ projective ranking observability led to authenticated projective recovery and an explicit projective API/CLI suitable for physical qualification.

## Build36 — soft physical channel

Reliability-aware Hamming decoding was added after geometry qualification.

## Build37 — blind scanner milestone

Blind scanner registration closed the first complete physical Format-v4 path with authenticated marked images and a rejected control.

## Build38 — smartphone strength 48

Physical channel measurements showed that strength 24 was insufficient for smartphone captures even with favorable geometry. Strength 48 was selected as the next experimental carrier level.

## Build39 — blind smartphone projective checkpoint

Large smartphone captures gained bounded downsampling, artwork quadrilateral recovery, and public-pilot projective refinement.

## Build40 — pilot-only residual field

A small bounded smooth residual warp was introduced above the global homography and rejected whenever independent held-out evidence did not support it.

## Build41 — first blind smartphone A/B milestone

The global basin finder was redesigned around a structural artwork anchor, bounded eight-coordinate refinement, proposal-only shortlist construction, held-out qualification, and a diverse two-geometry ensemble.

Result: all three controls reject; `A/angle` and `B/front` authenticate blind.

See [Smartphone Recovery](Smartphone-Recovery) for the current envelope.


## Build42 — qualified-bank/list data recovery

Build42 leaves Build41 geometry unchanged and adds a bounded post-geometry data fallback over the already-qualified bank. On the qualified Go 1.25.1 path, `A/mild` authenticates while `A/angle` and `B/front` remain direct Build41 passes.

## Build43 — proposal-only side-pair smartphone recovery

Build43 adds a bounded geometry fallback only after Build41 rejects. All six unordered side pairs are considered from image structure/public-pilot proposal evidence, candidate diversity is preserved, the bank is frozen before held-out qualification, and the unchanged Build42 decoder/HMAC path handles data. `A/front` now authenticates; controls remain 3/3 reject.

Final qualification also exposed a build-toolchain boundary: Go 1.26 replaced `image/jpeg` and decodes the canonical A/mild JPEG differently enough to alter geometry. Build43 therefore pinned Go 1.25.1 rather than retuning geometry.

The final 62-target qualification report records **Release baseline: PASS** and **Qualification corpus: PASS**. Four historical research targets remain red by design to preserve visibility into known v3/experimental limits; they are not release gates.

## Build44 — deterministic JPEG ingest and Go 1.26 qualification

Build44 moves JPEG rasterization into PixSeal through the pure-Go `internal/jpeglegacy` decoder, preserving the pre-Go-1.26 raster contract independently of the compiler standard library. Public deterministic fixture tests pass under Go 1.26.0, and the unchanged private smartphone matrix also passes: controls 3/3 reject; A/front, A/mild, A/angle and B/front authenticate; B/mild/B-angle remain informational rejects. Go 1.26.0 is therefore promoted as the qualified Build44 toolchain. No Format-v4, ECC/HMAC, strength or geometry retuning is involved.


## Build45 — B/mild failure decomposition

Build45 starts from the qualified Build44/Go 1.26 deterministic-JPEG baseline and deliberately changes no production geometry or protected-data rule. It adds structured phone diagnostics plus a strictly isolated reference-assisted supplied-geometry oracle. Preliminary retained-corpus oracle runs authenticate both B/mild and B/angle exactly, moving the next research question decisively to blind geometry acquisition/ranking.


## Build46 — qualified Build43 singleton handoff

The qualification-host Build45 blind run refined both difficult marked-B failures to the same structural state: many frozen Build43 proposals, exactly one held-out-qualified geometry, and no promoted Build42 bank. This is consistent with the existing production quorums rather than proof of an implementation bug. Build46 therefore leaves the two-geometry Build43 ensemble and three-geometry Build42 bank requirements unchanged, then measures whether the already-qualified singleton can authenticate diagnostically and how far it lies from the isolated reference oracle.


## Build47 — frozen candidate bank observability

Build46 ruled out lowering production quorum: both difficult B singletons fail HMAC and are geometrically wrong versus the post-hoc oracle. Build47 preserves the exact Build43 production proposal tier, then extends proposal breadth diagnostically through deeper cells on the same selected side pairs and finally through lower-ranked side pairs. Build43 production remains unchanged.

## Build48 — proposal-only local projective refinement

The corrected Build47 host run established that B/mild is not limited by deeper cells on the two production-selected side pairs: the oracle-nearest error stays 59.734 px. Extending to all six side pairs exposes a closer 34.049 px basin from `top+left`, side-pair rank 3, cell rank 0, but that candidate is still not held-out qualified. B/angle remains a distant false basin.

Build48 therefore keeps production untouched and performs a research-only bounded local projective refinement. At most two seeds per side-pair rank are selected by proposal score only. All refinements use proposal folds only and are frozen before held-out/full-pilot qualification. Diagnostic HMAC is available only after qualification; the SIFT/reference oracle is generated only after blind refinement outputs are fixed. At this research checkpoint, Build44 was the latest qualified milestone.


## Build49 — proposal-ranking observability

Build48 showed that the best known B/mild geometry was being removed by seed ranking before refinement: selected seed error was 46.202 px versus Build47's 34.049 px all-pair candidate. Refinement improved the selected seed only to 44.436 px and no candidate authenticated. Build49 therefore freezes geometry and measures proposal fold agreement, per-tile stability, pair/cell evidence and top-N-per-pair coverage. At this research checkpoint, Build44 was the latest qualified milestone.


## Build50 — top-4-per-pair local refinement

Build49 resolved the immediate seed-selection question: the B/mild 34.049 px oracle-nearest candidate is raw-proposal rank 3 within its side pair, while fold-min/balanced/tile-consistency alternatives rank it worse. Build50 therefore preserves the proposal score and changes only the research seed depth from Build48 top2 to top4. The local refinement algorithm, held-out qualification, Build42/HMAC and production Build43 path remain unchanged. At this research checkpoint, Build44 was the latest qualified milestone.


## Build51 — local proposal-surface observability

The completed host study classifies B/mild as `optimizer-opportunity`. Its 34.049 px target seed ends at 43.168 px under the standard coarse-to-fine refinement, but the local stencil contains `corner-2-x +2`, which improves both the frozen proposal score (+0.006966) and independent post-hoc oracle error (-1.607 px, to 32.442 px). B/angle has no equivalent better-both state and remains a distant `proposal-surface-misaligned` false basin. Build51 therefore closes the immediate score-vs-optimizer question in favor of testing optimizer scheduling first.

## Build52 — fine restart optimizer

Build52 keeps the same top4 seed bank and proposal score. For each untouched seed it runs the unchanged coarse-to-fine baseline plus an independent `2 -> 1 px` proposal-only restart and retains every accepted intermediate state. The complete state bank is frozen before held-out/full-pilot qualification; key/HMAC and reference/oracle evidence remain downstream. Build52 is research-only and, at this research checkpoint, Build44 was the latest qualified milestone.


## Build53 — coupled pair escape at coordinate-local roots

The qualified Build52 run closes as `optimizer-partial-gain` on B/mild and `optimizer-no-gain` on B/angle. Build53 keeps the same top4 seed bank and proposal score but expands the optimizer neighborhood only at proposal-defined 1 px coordinate-local roots. Each retained 2 px root is first tested with all individual +/-1 px moves; only if none improves proposal are all 112 coupled two-coordinate +/-1 px combinations evaluated. Up to eight pair states are retained by proposal rank. Qualification/HMAC and SIFT/reference remain strictly downstream. Build53 is research-only; At this research checkpoint, Build44 was the latest qualified milestone.


## Build65 — deterministic seed-parallel candidate

After Build64 qualified B/mild recovery, Build65 scheduled the independent deep-recovery seed branches concurrently and restored exact Build64 ordering before unchanged qualification/HMAC decode. The Go 1.26.0 host gate later passed exact nine-photo semantic equivalence, but Build65 was not promoted because the historical Build64 run lacks matched per-image timing and B/mild remained expensive at 828036 ms.

## Build66 — deterministic ordered-parallel decode qualified baseline

Build66 preserves the proven Build65 seed-parallel bank and targets the post-qualification data bottleneck. Qualified candidates are physically evaluated in bounded parallel batches, but batch results are consumed strictly in original Build64 order. The same-host gate reproduced exact Build64/65 semantics; B/mild improved 1.522x and the full nine-photo matrix improved 8.3%. Build66 is promoted as the current qualified smartphone baseline.


## Build74 — Build47 freeze profiling

After Build73 qualified ordered generation-three scheduling, residual deep geometry became sufficiently balanced that another scheduler change was not justified blindly. Build74 is therefore observability-only and reproduces the historical Build47 freeze line-for-line while timing structural seeding, plane construction, pair scoring, cells and production/depth/all-pairs basin tiers. Build73 remains the qualified baseline.


## Build75 — ordered-parallel Build47 basin candidate

Build74 closed the freeze measurement with exact 9/9 semantic equivalence. Basin generation is the dominant freeze region at 42.9–47.7 s (~77–79%) across all deep cases, from a fixed 16-task stream (4 production, 4 depth, 8 all-pairs). Build75 freezes those task inputs in historical order, computes them with one bounded pool, stores by task index and commits serially in original order. Pair ranking, cells, proposal count, frozen bank/order and all downstream semantics remain unchanged. Build73 remains qualified pending reproducible Build75 evidence.

## Build76 — ordered generation-two candidate design

Build75 reduced the Build47 freeze enough that residual prefix2 imbalance became visible. Build76 moves the deterministic ordered barrier one generation earlier, after `sibling1`, while reusing qualified Build75 freeze and qualified Build73/71 gen3/gen4 stages unchanged.


## Build84 — exact RGB fetch / bounds-check reduction

Selected from Build83 pprof: `samplePlaneLuminance` is 72.33% cumulative CPU while `mapPoint` is only 5.65%. Build84 changes only RGB address/bounds-check shape in continuation4, with exact float64 semantics and a benchmark-first stop rule.


### Build93 benchmark PASS / physical gate

Build93 exact protected-residue reuse passed the qualified Go 1.26.0 public benchmark (**4.341x** single candidate, **2.215x** batch8) and later completed two independent retained 9/9 physical semantic PASS runs. Build93 is now current; Build90 is previous. Normal `v4-extract-phone` uses Build93, while the explicit Build93 command remains a pinned requalification alias.
