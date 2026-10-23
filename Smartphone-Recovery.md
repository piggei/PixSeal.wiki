> **Current status (2026-10-23): Build98 is the qualified smartphone baseline; Build93 is previous. Normal `v4-extract-phone` uses Build98 and its separate production integration passed 9/9.** Build98 changes only Generation3 scoring by reusing the qualified Build84 exact reader; Build90 qualification and Build93 protected-residue reuse remain intact. See [Build98](Build98-Exact-Generation3-Fetch-Extension). Earlier build-specific sections below describe historical checkpoints.

## Completed research through Build97

The historical Build97 snapshot closed without promotion; normal `v4-extract-phone` remained Build93 through that experiment and now uses Build98. Build93's normal-entry-point integration also completed a separate exact 9/9 PASS on 2026-10-16.

[Build94](Build94-Qualified-Build93-Pipeline-Profiling) re-profiled the unchanged baseline and selected a luminance-plane experiment. [Build95](Build95-Exact-Gen4-Luminance-Plane) was exact but rejected on retained performance; [Build96](Build96-Gen4-Retained-Bottleneck-Profiling) confirmed the local gain did not transfer materially. [Build97](Build97-Gen4-Probe-Fetch-Extension) reused the exact reader in Gen4 probes, but two independent corrected comparisons failed the repeatable-performance rule, so it was not promoted.

## Build93 qualified exact protected-residue reuse

Build93 is the previous qualified runtime and supplies the protected-data layer inherited by Build98. It changes only post-qualification protected-data decode: each already-qualified homography samples the protected grid once, then Robust/Balanced/Capacity margins are derived from those exact local residue sums/counts in historical order. Geometry, Build90 ordered-parallel qualification, candidate order, list/HMAC behavior and wire/security semantics remain unchanged. Qualified Go 1.26.0 source/race/benchmark gates and two independent retained 9/9 physical semantic gates passed. See [[Build93 Exact Protected Residue Reuse|Build93-Exact-Protected-Residue-Reuse]].

## Build90 qualified ordered-parallel qualification

Build89 completed a 9/9 observability-only full-pipeline run and identified qualification, not the projective reader, as the largest B/mild stage: 61,193 ms of 149,504 ms deep recovery, with 937 frozen candidates and 935 accepted. Build90 therefore parallelizes only qualification execution after the complete geometry bank is frozen. Each worker runs the unchanged Build68 public-pilot qualification on one frozen hypothesis, writes the result to the original bank index, and a serial commit reconstructs exact evaluation counts and accepted-candidate order before the unchanged ordered protected-data decoder. Secret key, payload, ECC and HMAC cannot affect this scheduling.

Public benchmark/race evidence measured 4.283x high-pass and 3.981x early-reject qualification speedup. Three retained full physical matrices passed exact 9/9 semantics. Build91 then compared Build84 and Build90 contemporaneously in AB/BA order and confirmed paired means of -29.89% B/mild deep total with 4.286x faster qualification, and -4.00% B/angle deep total with 4.866x faster qualification. Geometry/decode remained comparable inside pairs. **At the Build91 checkpoint Build90 became qualified over Build84; Build93 superseded Build90 at that checkpoint; Build98 is now current and Build93 previous.** See [[Build90 Ordered Parallel Qualification|Build90-Ordered-Parallel-Qualification]] and [[Build91 Paired Build84/Build90 Physical AB|Build91-Paired-Build84-Build90-Physical-AB]].

> **Previous Build84 qualified baseline:** two independent Go 1.26.0 9/9 physical runs preserved exact deep semantics/workload and completed in 748,902 / 746,902 ms (747,902 ms mean).

## Build83 observability-only profiling checkpoint

> **Historical Build83/84 status:** at that checkpoint Build84 became qualified after Build83 profiling; Build90 and Build93 later became qualified; Build98 is now current and Build93 previous, while Build84 is an earlier qualified baseline.


At the Build93 checkpoint, Build93 was the qualified smartphone baseline; Build90 is previous and Build84 an earlier qualified baseline. Build81 and Build82 remain semantic-valid but non-promoted experiments. Build83 profiling then selected RGB/luminance fetch as the measured target that became Build84.

Build83 restores the active phone deep fallback to Build76 and performs no runtime optimization. Public deterministic `testing.B` benchmarks and CPU profiling now measure the historical projective reader, `homography.mapPoint`, `samplePlaneLuminance`, DCT accumulation and the closed Build82 reader as a comparator. See [[Build83 Projective Sampler CPU Profiling|Build83-Projective-Sampler-CPU-Profiling]].

## Build80/81 closed performance experiments

Build80 preserved the complete Build76 semantic matrix but regressed physical performance because cache preparation and fallback duplicated work. Build81 removed that machinery and remained exactly equivalent, but two physical runs still failed to demonstrate a material, repeatable gain. Both remain research evidence only; neither is a qualification baseline.

> **Historical qualified checkpoint — Build73:** two independent retained Go 1.26.0 gates passed exact 9/9 equivalence and reproduced the ordered generation-three scheduling gain. Build73 was later superseded by Build75 and then Build76.

> **Historical qualified checkpoint — Build71:** it parallelizes only frozen fourth-generation proposal-only subtrees, restores them in exact original order, and passed two independent retained Go 1.26.0 qualification runs with exact Build68 semantics.

Build72 preserved the complete Build71 semantic matrix and measured the third prefix generation as the dominant remaining public-only work on the difficult paths. Build73 therefore evaluates `single3/pair3/continuation3/sibling3` subtrees in one bounded global pool, commits them by frozen original index, and then feeds the unchanged Build71 generation-four pool. Two independent Build73 physical runs later passed exact semantics and promoted that scheduler at its checkpoint; Build76 later superseded it; Build84 and Build90 were later qualified successors, and Build93 was subsequently qualified; Build98 is current and Build93 previous.

## Build69 historical research status — geometry-generation profiling

Build71 is the historical qualified ordered-generation-four milestone; Build75 is the historical ordered-basin milestone; Build76 is the historical generation-two baseline; Build84 is an earlier qualified RGB-fetch baseline; Build90 is an earlier qualified baseline; Build98 is current and Build93 previous. Build69/70 were observability-only wrappers that first exposed a runaway seed and then localized its genealogy. Build71 evaluates seed prefixes through `sibling3`, freezes all fourth-generation inputs in original order, runs independent `single4/pair4/continuation4` subtrees in one bounded pool, and commits results in original order before unchanged Build68 qualification and Build66 ordered decode. Two retained runs reproduced exact semantics and a ~34.4% mean full-matrix reduction versus the retained Build68 timing reference.

See [Build69 — Geometry Generation Profiling](Build69-Geometry-Generation-Profiling).

## Build64 qualified production status

Build63 produced the first blind authenticated B/mild recovery: 937 final continuation states, 935 qualified, 1 HMAC-authenticated; the successful state is 28.868 px from the independent oracle and is not the geometric minimum. B/angle has 6198 final continuation states, 0 qualified and 0 authenticated. Build64 preserves the Build44-qualified phone path and invokes the exact deep recovery only after the historical path fails. The complete deep bank is frozen proposal-only before qualification/HMAC. The full nine-photo matrix passed under Go 1.26.0, so Build64 replaced Build44 at that checkpoint. Build66 later preserved those semantics exactly and qualified ordered-parallel decode; Build68 preserved those semantics while reusing the post-freeze pixel plane and became the qualified baseline at that checkpoint; Build76 later superseded it; Build84 later superseded Build76; Build90 was later qualified and is an earlier baseline; Build98 is current and Build93 previous.

See [Build64 — Deep Recovery Qualified Baseline](Build64-Deep-Recovery-Qualified-Baseline).

## Build63 research status

Build62 qualified-host result: B/mild freezes 492 fourth-pair states, 491 qualified and 0 HMAC; the best qualified target state reaches 24.056 px from its exact 25.641 px parent. B/angle freezes 3746 fourth-pair states with 0 qualified and 0 HMAC. Build63 continues every retained Build62 fourth-pair state with bounded proposal-only 1px coordinate descent, freezes the complete banks before qualification/HMAC and keeps oracle post-hoc.

## Why smartphone strength is 48

The first smartphone physical experiment used strength 24. Reference-assisted diagnostics showed that even with favorable geometry, too many data-channel errors remained for reliable authenticated recovery. Strengths 24, 32, 40, 48, 56, and 64 were compared; 48 was selected as the first meaningful increase without unnecessarily moving to 56/64.

Subsequent strength-48 photographs demonstrated that the channel contains enough information to authenticate when geometry is sufficiently accurate. The remaining blocker therefore moved from embedding energy to blind spatial registration.

## Build39: global projective basin

Build39 introduced:

```text
very-large-image input
    ↓
bounded internal downsample
    ↓
artwork quadrilateral detection
    ↓
projective seed
    ↓
public-pilot projective refinement
    ↓
spatially disjoint proposal / validation
```

It established the correct architectural basin but did not claim complete physical recovery.

## Build40: residual warp

Build40 tested a small smooth pilot-only residual correction above the Build39 projective solution. The residual is bounded, smooth, proposal-fitted, and held-out validated.

On the real corpus the residual often improved proposal evidence without enough held-out support, so it was correctly rejected. This showed that the main blocker was still the global projective basin.

## Build41: blind basin recovery

Build41 changes only the global smartphone registration front end.

### Evidence split

For public pilot tile `(tx, ty)`:

```text
fold = (tx + 2*ty) mod 3
```

- fold 0: permanently held out during proposal construction
- folds 1+2: proposal evidence

The held-out fold is not sampled during boundary refinement, shape fitting, phase search, fine proposal refinement, or shortlist construction.

### Search pipeline

1. bounded internal downsample;
2. structure-only artwork boundary selection;
3. ±56 working-image-pixel bounded refinement of all eight corner coordinates;
4. proposal-only cyclic pilot fitting;
5. proposal-only translation to restore physical origin `(0,0)`;
6. fine proposal-only variants for the strongest candidates;
7. freeze complete shortlist;
8. held-out qualification;
9. complete-pilot origin, score, and margin checks;
10. choose a diverse two-geometry ensemble;
11. optionally attempt the unchanged Build40 residual;
12. decode the unchanged protected channel and authenticate with HMAC.

## Build42: qualified-bank / list-decoder data recovery

Build42 does not reopen geometry. When Build41 has already qualified a geometry bank but the normal two-geometry soft decoder fails authentication, Build42 keeps the frozen qualified bank, evaluates deterministic three-geometry data ensembles, and applies a bounded Hamming list decoder. HMAC remains final authentication and never participates in geometry search.

In the Build43-qualified path this closes `A/mild`, while `A/angle` and `B/front` remain direct Build41 passes. Build44 reproduces the same behavior under the qualified Go 1.26.0 toolchain via deterministic JPEG ingest.

## Build43: side-pair fallback for A/front

Build43 runs only after Build41 geometry rejection. It models the artwork as four sides, evaluates all six unordered side pairs, preserves multiple offset/angular/fine/complement basins, freezes at most 32 proposal-only candidates, and only then exposes the frozen bank to the unchanged held-out qualification and Build42 data decoder.

This closes the `A/front` geometry gap without changing Format-v4, strength 48, pilot identity, ECC, whitening, HMAC, or Build42 data recovery.

## Current private strength-48 matrix

Qualified Build98 on **Go 1.26.0**; both promotion runs and normal-command integration satisfy all nine expected outcomes:

| Capture | Qualified path | HMAC |
|---|---|---|
| control/front | rejection | REJECT |
| control/mild | rejection | REJECT |
| control/angle | rejection | REJECT |
| A/front | historical Build43 side-pair / Build42 data | PASS |
| A/mild | historical Build41 geometry / Build42 list data | PASS |
| A/angle | direct Build41 | PASS |
| B/front | direct Build41 | PASS |
| B/mild | qualified Build98 deep recovery | PASS |
| B/angle | expected blind-registration rejection | REJECT |

The earlier Build43/44 matrix rejected B/mild as well; Build64 first qualified its recovery and later baselines preserve it. B/angle remains open. Nine-photo PASS describes the expected behavior of all nine rows, not nine authenticated messages. See [Build98](Build98-Exact-Generation3-Fetch-Extension).

## Go 1.26 JPEG compatibility boundary

Go 1.26 replaced the standard-library JPEG decoder. During final Build43 qualification, the exact same canonical `phone-a-mild.jpg` bytes decoded to different Y/Cb/Cr samples under Go 1.26.0 than under Go 1.25.1. That upstream raster difference is enough to change the public geometry result. Rebuilding the same Build43 source with Go 1.25.1 restores the qualified A/mild HMAC PASS.

Build43 pinned Makefile build/test commands to **Go 1.25.1** rather than retuning geometry around a toolchain-specific raster. Build44 resolves the issue by owning JPEG decoding and is qualified with **Go 1.26.0**. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).

## Public and private gates

Build43 public synthetic gate:

```sh
make v4-build43-phone-side-pair-test
```

Opt-in private physical gate:

```sh
make v4-build43-phone-physical-test
```

Build44 commands select the qualified Go 1.26.0 toolchain through the Makefile. Historical Build41/42/43 gates remain available for regression. The physical images themselves are not distributed. See [Private Corpus Policy](Private-Corpus-Policy).


## Build45 research snapshot

At this research checkpoint, Build44 was the qualified smartphone baseline. Build45 targets `B/mild` diagnostically before any new production tuning. `make v4-build45-phone-diagnostic` records Build41 state, all six Build43 side-pair scores, frozen/qualified counts, Build42 list activity and HMAC outcome. `make v4-build45-phone-oracle-diagnostic` is lab-only and may use SIFT/reference geometry solely to isolate channel capacity. The preliminary oracle authenticates both B/mild and B/angle, so strength/ECC/HMAC are not reopened. See [[Build45 Phone Failure Decomposition|Build45-Phone-Failure-Decomposition]].


## Build46 research snapshot

The completed Build45 host study shows that B/mild and B/angle are not pure "no geometry" failures: Build43 freezes 32/28 candidates and one candidate in each capture survives held-out qualification. Production still rejects because Build43 requires two qualified geometries for its direct ensemble; Build42 requires three for its bank. Build46 keeps these quorums unchanged and tests the already-qualified singleton only after qualification, with optional post-hoc oracle corner-distance comparison. See [[Build46 Qualified Geometry Handoff|Build46-Qualified-Geometry-Handoff]].

## Build48 research status

B/mild remains the primary unresolved marked capture. Build47 showed no gain from deeper cells on the two production-selected pairs, but all-pair extension exposed a 34.049 px oracle-nearest basin from `top+left` rank 3. Build48 now tests bounded proposal-only local projective refinement of independently selected per-pair seeds. No production phone decoder behavior changes.


## Build49 research status

B/mild remains primary. Build48 increased qualified selected seeds but authenticated none, and its closest selected geometry (46.202 -> 44.436 px after refinement) was worse than Build47's unselected 34.049 px all-pair candidate. Build49 therefore studies proposal ranking rather than widening refinement. B/angle remains informational.


## Build50 research status

B/mild remains primary. Build49 shows its best known 34.049 px basin is raw-proposal rank 3 within `top+left`, so Build48's top2 seed selector excluded it by one rank. Build50 keeps the same proposal score and tests top4-per-pair local refinement. The top2 and top4 summaries are nested subsets of one blind run. B/angle remains informational because its nearest generated geometry is still ~5.45 kpx from the oracle.


## Build51 research result

Build51 closes B/mild as `optimizer-opportunity`. On the 34.049 px target seed, the ordinary coarse-to-fine path ends at 43.168 px after 9 accepted proposal-improving moves, of which only 2 improve oracle error and 7 worsen it. The fixed stencil nevertheless contains `corner-2-x +2`, which raises proposal by `+0.006966` and lowers post-hoc oracle error by `1.607 px` to 32.442 px. The standard schedule misses that exact state because coarse accepted moves change the seed before the 2 px stage. B/angle has no better-both stencil point and remains `proposal-surface-misaligned` / informational.

## Build52 research result

The qualified Go 1.26.0 host closes Build52. B/mild is `optimizer-partial-gain`: the 34.049 px seed has a retained best-oracle state at 31.747 px and a retained held-out-qualified state at 32.442 px, but no state authenticates. B/angle is `optimizer-no-gain`. At this research checkpoint, Build44 was the latest qualified milestone. See [[Build52 Fine Restart Optimizer|Build52-Fine-Restart-Optimizer]].

## Build53 research result

B/mild remains primary. Build53 keeps the same top4 seeds and proposal score, retains proposal-only 2 px roots, and identifies roots with no proposal-improving individual +/-1 px move. Only those proposal-defined coordinate-local roots receive a bounded coupled +/-1 px two-coordinate scan (112 combinations, top 8 proposal-improving states retained). The complete geometry bank is frozen before held-out/full-pilot qualification; HMAC remains downstream and SIFT/reference geometry remains post-hoc. See [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]].


## Build54 research result

The qualified Build54 host run confirms `continuation-qualified-gain` for B/mild: candidate 10 retains 34 continuation states and reaches a held-out-qualified 30.539 px intermediate, improving its pair-rank-1 parent by 1.908 px. No continuation state authenticates. The B/angle target is `continuation-not-triggered`. See [Build54 Post-Pair Continuation](Build54-Post-Pair-Continuation).

## Build55 research status

Build54's Gauss-Seidel continuation can hide useful sibling moves because each accepted coordinate modifies the state before later axes are tested. Build55 therefore evaluates all 16 independent +/-1 px single-coordinate siblings from every frozen Build54 continuation parent and retains every proposal-improving sibling before held-out/full-pilot qualification or diagnostic HMAC. A post-hoc design probe at the qualified 30.539 px B/mild state finds a `corner 2 / x +1 px` sibling that improves proposal and oracle error to about 29.778 px while remaining qualified, but it does not authenticate. See [Build55 Continuation Sibling Stencil](Build55-Continuation-Sibling-Stencil).


## Build55 — continuation sibling stencil

The qualified Go 1.26.0 host result confirms that coordinate order still hides useful geometry. On the B/mild target, an independent sibling from the 30.539 px continuation parent raises proposal `0.257772 -> 0.266832`, reduces post-hoc oracle error to 29.778 px and remains held-out-qualified; HMAC is still false. The target closes as `sibling-qualified-gain`. B/angle remains `sibling-not-triggered`.

## Build56 — second pair escape from proposal-local siblings

A post-hoc design probe around the exact 29.778 px Build55 sibling finds no proposal-improving independent +/-1 px single-coordinate move, so it is coordinate-local under the Build55 stencil. The same frozen state nevertheless exposes five proposal-improving coupled +/-1 px two-coordinate moves; one retained probe state reaches about 28.514 px while remaining qualified, with HMAC still false.

Build56 turns that observation into a generic blind diagnostic. Every frozen Build55 sibling is first tested against all 16 independent +/-1 px moves using proposal only. Only proposal-local siblings receive the 112-combination coupled pair stencil, retaining at most eight states by proposal. The full bank is frozen before qualification/HMAC and reference geometry remains post-hoc. At this research checkpoint, Build44 was the latest qualified production milestone.

## Build56 qualified result

The qualification-host Build56 artifact confirms `sibling-pair-qualified-gain` on B/mild. Target candidate 10 retains 65 second-pair states; second-pair rank 2 from the qualified 29.778 px sibling improves proposal `0.266832 -> 0.273793` and post-hoc oracle error `29.778 -> 28.514 px`, remains qualified and does not authenticate. Across the complete bank, B/mild freezes 68 second-pair states (51 qualified, 0 authenticated) and B/angle freezes 176 (0 qualified, 0 authenticated). Target B/angle candidate 18 remains `sibling-pair-not-triggered`.

## Build57 — continuation after the second pair escape

Build57 does not select the 28.514 px B/mild state using oracle or qualification. It reproduces the complete Build56 blind bank and continues **every retained second-pair state** with bounded 1 px proposal-only coordinate descent for at most eight passes, retaining every accepted intermediate. The complete continuation bank is frozen before held-out/full-pilot qualification and diagnostic HMAC; SIFT/reference geometry remains post-hoc. At this research checkpoint, Build44 was the latest qualified production milestone.



## Build58 — sibling stencil after second-pair continuation

The qualified Build57 host artifact improves B/mild further to a 26.968 px qualified intermediate but still produces no HMAC. Build58 does not select that state. It evaluates all 16 independent +/-1 px coordinate siblings from every retained Build57 continuation state against the identical parent, freezes the complete bank, and only then applies qualification/HMAC. SIFT/reference geometry remains post-hoc. At this research checkpoint, Build44 was the latest qualified production milestone.


## Build67 observability-only profiling

Build67 starts from the qualified Build66 path and changes no recovery decision. It records deep-fallback geometry, pixel-plane preparation, qualification and decode wall time, separates protected-margin sampling worker time from list/Hamming/HMAC worker time, and counts physical/speculative batch work separately from the unchanged logical Build64 telemetry. At that profiling checkpoint Build66 remained the qualified baseline. See [[Build67 Deep Recovery Profiling|Build67-Deep-Recovery-Profiling]].

## Build65 result / Build66 qualified performance baseline

Build65 passed the complete nine-photo exact-equivalence gate and reproduced all Build64 semantic telemetry, but it was not promoted because no matched Build64 `elapsed_ms` artifact exists and B/mild still required 828036 ms.

Build66 preserves Build65 seed-parallel geometry and changes only protected-data scheduling after the bank is frozen and qualified: qualified candidates are evaluated in bounded parallel batches, then consumed strictly in Build64 order. The same-host gate preserved exact semantics while B/mild improved 1.522x and the full matrix improved 8.3%; Build66 became the qualified baseline at that checkpoint and was later superseded by Build68. See [[Build65 Deterministic Seed-Parallel Recovery|Build65-Deterministic-Seed-Parallel-Recovery]] and [[Build66 Ordered Parallel Decode|Build66-Ordered-Parallel-Decode]].


## Build68 qualification pixel-plane reuse

The returned Build67 profile preserves exact Build66 semantics and identifies serial qualification as the dominant B/mild implementation cost: 307583 ms qualification versus 35828 ms ordered decode wall. The full-pilot detector was rebuilding the same image raster into a fresh `pixelPlane` for each candidate even though the recovery path already owned one.

Build68 adds a separate exact plane-consuming detector and uses the existing post-freeze plane through full-pilot qualification and protected-data sampling. No geometry, threshold, candidate order, Build66 batch scheduling, ECC/Hamming or HMAC behavior changes. Two independent retained Build68 physical gates then passed exact semantic equivalence. B/mild qualification fell from Build67 307583 ms to 58374 / 64253 ms while all logical counters, HMAC/payload outcomes, controls and B/angle rejection remained unchanged. Build68 became the qualified smartphone baseline at that checkpoint; later baselines superseded it and Build90 was later qualified and is an earlier baseline; Build98 is current and Build93 previous. See [[Build68 Qualification Plane Reuse|Build68-Qualification-Plane-Reuse]].

## Build74 result and Build75 candidate

The retained Build74 Go 1.26.0 physical gate passed the complete 9/9 semantic matrix over qualified Build73. The residual Build47 freeze is dominated by basin generation: 42.9–47.7 s of 54.9–62.1 s total freeze in every deep case, from exactly 16 basin tasks (4 production, 4 depth, 8 all-pairs). Build75 therefore preserves the exact Build47 task order, computes those public-only basin calls in one bounded pool and commits strictly by original task index. Build73 remained the qualified smartphone baseline at that checkpoint until Build75 independently reproduced the full physical gate. See [[Build75 Ordered-Parallel Build47 Basins|Build75-Ordered-Basin-Parallel]].

## Previous qualified baseline — Build84

Build84 preserves the complete qualified Build76 search/ordering path and changes only continuation4 FoldScore RGB fetch/address shape. Five-run Go 1.26.0 reader means improved 5.81–7.37% on the public front/mild/angle fixtures. Two independent physical runs then passed exact 9/9 semantics at 748,902 / 746,902 ms full-matrix, 747,902 ms mean versus Build76 758,102 ms.

B/mild remains exactly `79259 / 937 / 935 / 691 / 2120047` with HMAC/payload PASS; B/angle remains `334857 / 6198 / 0` and REJECT. At the Build93 checkpoint, Build93 was the qualified smartphone baseline; Build90 is the previous qualified reference, with Build84 and Build76 earlier qualified baselines. Build81/82 are non-promoted and Build83 remains observability-only evidence.
## Build78 continuation4 profiling

At the Build78 checkpoint, Build76 was the qualified smartphone recovery baseline. Build78 changes no recovery decision; it instruments continuation4 internals after Build77 showed the gen4 pool is already saturated.



## Build79 FoldScore kernel profiling

At the Build79 checkpoint, Build76 was the qualified smartphone recovery baseline. Build78 passed the retained 9/9 matrix and showed that `experimentalV4PhoneBuild41FoldScore` consumes 99.92% of B/mild and 99.91% of B/angle continuation4 worker time. Build79 therefore changes no recovery decision and profiles only that kernel. Exact counters cover all continuation FoldScore work; deterministic sampled timing and post-result replay separate projective block-read cost into homography mapping, bilinear luminance sampling and DCT accumulation. See [Build79 FoldScore Kernel Profiling](Build79-FoldScore-Kernel-Profiling).


### Build93 qualified exact protected-residue reuse

Build93 passed qualified Go 1.26.0 exactness/race and public benchmark gates (**4.341x** single candidate, **2.215x** batch8), then two independent retained 9/9 physical semantic gates. B/mild preserved the exact historical workload and in both runs executed `696` protected sampling passes for `2,086` profile derivations. Two-run mean protected decode is **11,378.5 ms**, 2.941x faster than the Build92 Build90 measurement, and deep recovery is **86,808.5 ms**, 26.50% below the Build90 paired reference. Build93 became qualified at that checkpoint; Build98 is now current and normal `v4-extract-phone` uses Build98.
