## Build81 — exact luminance LUT candidate

Build80 is closed as a semantic PASS / performance FAIL: full matrix 806,849 ms versus the Build76 mean 758,102 ms, while B/angle geometry rose to 211,148 ms. Build81 removes the failed spatial-cache machinery and uses three exact 256-entry `float64` RGB product tables only in continuation4 FoldScore. Exhaustive RGB and downstream bit-equivalence regressions are required before physical timing.

## Build80 — exact local luminance cache candidate

Build79 passed exact 9/9 semantics and measured authoritative projective block reads at 97.20% of sampled B/mild FoldScore time and 97.47% on B/angle. Build80 keeps qualified Build76 ordering and all protected-data semantics frozen while replacing only continuation4 block luminance sampling with an exact bounded local cache. Local tests require bit-identical block/FoldScore results, exact continuation states and exact Build76 blind-bank output. Build76 remains qualified pending two physical confirmation runs.

## Build79 — FoldScore kernel profiling

Build78 passed the retained Go 1.26.0 9/9 semantic-equivalence matrix and showed that FoldScore consumes essentially all continuation4 worker time: 67,777 / 67,832 ms on B/mild (99.92%) and 500,211 / 500,652 ms on B/angle (99.91%). Build79 preserves the complete qualified Build76 recovery and profiles only continuation4 FoldScore internals. Exact counters cover every call; a deterministic 1/64 public-index sample times authoritative projective block reads, then replays one successful block after the authoritative score to separate homography mapping, bilinear luminance sampling and DCT accumulation. Build79 is observability-only and non-promotable from timing. See [Build79 FoldScore Kernel Profiling](Build79-FoldScore-Kernel-Profiling).

## Build77 — generation-four internal-cost profiling

## Build78 — continuation4 internal profiling

Build77 passed the retained 9/9 matrix and showed that gen4 scheduling is already saturated while continuation4 dominates B/angle gen4 worker time. Build78 preserves Build76 semantics and instruments only the existing Build55 continuation loop to separate score work from rejects, non-improving probes and retained states.


Build77 is observability-only over the qualified Build76 baseline. It preserves the exact Build76 task stream and ordered commits, while decomposing existing generation-four work into `single4`, `pair4` and `continuation4` worker time/evaluation counts. Build76 remains the qualified baseline. See [Build77 Generation-Four Internal-Cost Profiling](Build77-Generation4-Internal-Cost-Profiling).

## Build76 — qualified ordered generation-two baseline

Two independent retained Go 1.26.0 nine-photo runs passed exact semantics. Full-matrix elapsed was 764,104 and 752,100 ms (758,102 ms mean) versus Build75 836,722.5 ms mean. B/mild remains `79259 / 937 / 935 / 691 / 2120047`, physical decode 696, speculative 5, HMAC/payload PASS; B/angle remains `334857 / 6198 / 0`, REJECT. Build76 is promoted as the current qualified smartphone baseline. A later interrupted invocation exposed non-atomic diagnostic publication; the finalized gate stages outputs and publishes only after a full PASS. See [Build76 Ordered Generation-Two Parallel](Build76-Ordered-Generation2-Parallel).

## Build73 — qualified ordered generation-three parallel baseline

Build72 passed the retained Go 1.26.0 9/9 semantic gate and measured the late third prefix generation as the new critical region: `pair3 + continuation3 + sibling3` contribute 66.5% of cumulative prefix worker time on `B/angle` and 46.0% on `B/mild`, rising to 73.6% and 57.4% inside their deterministic dominant prefix seeds. Build73 preserves the same search but freezes after `sibling2`, processes independent generation-three subtrees with one bounded pool, commits by original task index and then reuses the qualified Build71 generation-four pool. Two independent retained Go 1.26.0 physical runs later passed exact 9/9 semantic equivalence. Full-matrix elapsed was 1,014,434 / 1,047,729 ms versus retained Build71 1,263,623 ms; Build73 was promoted at that checkpoint and was later superseded by Build75. See [Build73 Ordered Generation-Three Parallel](Build73-Ordered-Generation3-Parallel).

## Build72 — prefix-stage profiling snapshot

Build71 qualification leaves the prefix through `sibling3` as the measured geometry critical path, especially on `B/angle`. Build72 makes no scheduling or algorithm change: it times fourteen existing public-only prefix stages, aggregates stage work across all seeds, and records the deterministic maximum-evaluation prefix seed genealogy. Build71 remains the current qualified smartphone baseline. See [Build72 Prefix Stage Profiling](Build72-Prefix-Stage-Profiling).

## Build71 — qualified ordered generation-four parallel baseline

Two independent retained Go 1.26.0 physical runs pass the complete 9/9 matrix with exact Build68 semantics. Full-matrix elapsed is 1,233,478 and 1,263,623 ms versus the retained Build68 reference 1,902,847 ms; `B/angle` averages ~2.120x faster and `B/mild` ~1.292x faster. Build71 is promoted as the current qualified smartphone baseline. See [Build71 Ordered Generation-Four Parallel](Build71-Ordered-Generation4-Parallel).

## Build70 — dominant-seed genealogy profiling snapshot

Build69's qualified-host gate passed semantic equivalence and showed that one seed branch consumes almost the entire seed-parallel critical path. Build70 keeps Build68 qualified semantics frozen and adds only dominant-seed identity plus per-generation evaluation/state telemetry. Build68 remains the current qualified smartphone baseline.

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

# Development History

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
