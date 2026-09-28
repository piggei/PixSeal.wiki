## Current — Build71 ordered generation-four parallel candidate over qualified Build68

Build68 is the qualified smartphone baseline. It preserves the complete Build66/Build64 recovery semantics exactly while reusing the already-built pixel plane during full-pilot qualification. Build67 selected that qualification optimization; Build69/70 subsequently localized the remaining geometry cost and selected Build71 scheduling. New experiments must start from the frozen Build68 semantic baseline rather than retuning the qualified path.

# Roadmap

PixSeal development follows qualification evidence rather than a fixed feature checklist.

## Current priorities after Build68 qualification


### Build71 ordered generation-four parallel performance candidate

Build70 passed exact retained-corpus semantic equivalence and identified the fourth generation as the largest common independent region in the runaway branch: 56.5% of dominant-seed evaluations on `B/mild` and 73.4% on `B/angle`. Build71 preserves the exact Build64/68 search but splits scheduling into two deterministic barriers: bounded parallel seed prefixes through `sibling3`, then one global bounded worker pool for all frozen `single4 -> pair4 -> continuation4` subtrees, followed by original-index commit.

Build68 remains the qualified baseline. Build71 may be promoted only after exact 9/9 semantic equivalence and reproducible same-host performance evidence. See [[Build71 Ordered Generation-Four Parallel|Build71-Ordered-Generation4-Parallel]].

### Build70 physical result

Build70 passed the retained physical gate and selected Build71 without changing geometry semantics. Dominant branches were seed 67 (pair/rank 3/3) for `B/mild`, 73922/79131 seed evaluations, and seed 98 (6/4) for `B/angle`, 267775/334749. See [[Build70 Dominant Seed Genealogy Profiling|Build70-Dominant-Seed-Genealogy-Profiling]].

### Build69 geometry-generation profiling — completed

The retained Go 1.26.0 gate passed all nine semantic outcomes and exact deep counters. Build69 ruled out a broadly distributed seed workload and a simple "more workers" solution. See [[Build69 Geometry Generation Profiling|Build69-Geometry-Generation-Profiling]].

### Build68 qualification pixel-plane reuse

Build67 has completed the retained nine-photo profile with semantic PASS. B/mild spent 307583 ms in qualification, compared with 35828 ms ordered decode wall and only 7061 ms summed list/Hamming/HMAC worker time. Code inspection found that the historical full-pilot detector rebuilds `newPixelPlane(img)` for every candidate even though qualification already owns a reusable plane.

Build68 changes only that implementation detail through a separate exact plane-consuming detector. Two independent Go 1.26.0 retained-corpus gates passed exact semantics; B/mild qualification averaged 61,313.5 ms versus Build67 307,583 ms. Build68 is now the qualified baseline. The next performance research target is geometry-generation cost, especially the B/angle negative path, without changing the qualified semantics. See [[Build68 Qualification Plane Reuse|Build68-Qualification-Plane-Reuse]].

### Broaden blind smartphone robustness

Build43 closes `A/front` while preserving the qualified A/mild/A-angle/B-front paths and all three control rejections. Build64 closes retained `B/mild` with authenticated deep recovery. The remaining marked smartphone research case is:

- `B/angle`.

Future geometry work must preserve:

- all three control rejections;
- `A/front` Build43 HMAC PASS;
- `A/mild` Build42 HMAC PASS;
- `A/angle` and `B/front` Build41 HMAC PASS;
- Build37 scanner qualification;
- frozen Format-v3 behavior;
- locked Format-v4 pilot and data-channel definitions.

### Deterministic JPEG ingest — completed in Build44

Build43 discovered that Go 1.26's replacement `image/jpeg` decoder produces a different raster for the canonical smartphone JPEG corpus. Build44 now owns JPEG decoding through a deterministic pure-Go legacy decoder and has physically qualified Go 1.26.0 on the unchanged smartphone matrix. No geometry retuning was used to compensate for the upstream decoder change.

### Avoid unnecessary carrier changes

Current evidence does not justify increasing smartphone strength above 48 or redesigning the data channel. Several reference-assisted diagnostics and the Build41–43 physical PASS cases show that usable signal already survives.

### Maintain portability

The reusable core must continue to compile for Linux, Windows, Android, and iOS targets.

### Build a graphical frontend

A future GUI is planned, particularly for mobile use. It should remain a frontend over the qualified Go core rather than a separate algorithm implementation.

## Explicit non-goals for the next step

Do not reopen these areas without new evidence:

- Format-v3 wire format;
- locked v4 pilot identity;
- v4 whitening/HMAC domains;
- Hamming ECC solely because a geometry case fails;
- smartphone strength above 48 solely to compensate for registration;
- HMAC-guided geometry selection;
- memorization of the private physical corpus.



## Build65 result / Build66 qualified performance baseline — completed

Build65 has completed the Go 1.26.0 host gate with exact Build64 semantic equivalence across all nine retained photos. It is not promoted: the historical Build64 artifact has no matched per-image `elapsed_ms`, and B/mild still required 828036 ms in Build65 while logically evaluating 691 candidates / 2,120,047 list frames.

Build66 keeps the proven seed-parallel blind bank and targets only the protected-data loop. Qualified candidates are evaluated in bounded parallel batches, but results are consumed strictly in original Build64 order; only the logical prefix through the first HMAC success contributes to output or semantic telemetry.

Same-host Build66 result: exact semantic equivalence; B/mild 828036 -> 544038 ms (1.522x); complete nine-photo matrix 2372255 -> 2175687 ms (-8.3%).

Promotion requires both:

- exact Build64 semantic/evaluation/bank/qualification/logical-decode/list-frame telemetry and the unchanged nine-photo outcomes;
- a useful same-host wall-clock improvement, measured against the retained Build65 timing matrix.

Build66 became the qualified baseline after exact same-host equivalence and useful performance gain; Build68 later superseded it. See [[Build65 Deterministic Seed-Parallel Recovery|Build65-Deterministic-Seed-Parallel-Recovery]] and [[Build66 Ordered Parallel Decode|Build66-Ordered-Parallel-Decode]].

## Build64 qualification — completed

The Build63 blind recovery has been promoted as the final additive Build64 fallback without regressing the historical matrix. The complete nine-photo gate passed: controls reject; A/front/A/mild/A/angle/B/front preserve their previous authenticated paths; B/mild authenticates through Build64; and B/angle remains rejected. See [[Build64 Deep Recovery Qualified Baseline|Build64-Deep-Recovery-Qualified-Baseline]].

## Historical: Build58

1. Keep production Build43/42, Build44 qualification, strength 48, pilot, ECC/Hamming, whitening/HMAC domains and all qualification/quorum thresholds frozen.
2. Treat Build56 as closed: B/mild is `sibling-pair-qualified-gain` with a qualified 28.514 px second-pair state and no HMAC; B/angle target is `sibling-pair-not-triggered`.
3. Reproduce the complete Build56 blind bank without changing proposal score, sibling generation or second-pair retention.
4. Continue **every retained Build56 second-pair state** with the established bounded 1 px proposal-only coordinate descent for at most eight passes.
5. Retain every accepted proposal-improving intermediate rather than privileging the endpoint.
6. Freeze the complete B/mild+B/angle second-pair + continuation bank before held-out/full-pilot qualification; keep HMAC downstream and SIFT/reference oracle post-hoc.
7. Use B/mild as the primary historical research gate and B/angle as informational. At that checkpoint, any promoted production candidate still had to re-pass the full Build44-derived physical gate; Build64 later did so successfully.


### Build46 — qualified singleton handoff

Build45 is complete as a diagnostic decomposition: B/mild and B/angle each retain exactly one held-out-qualified Build43 candidate, while the reference-assisted oracle authenticates both captures. Build46 keeps all production thresholds frozen and determines whether that singleton itself authenticates after qualification. If it does, the next geometry experiment should seek a second independent qualified basin; if it does not, oracle distance will decide whether the surviving basin needs precision/refinement work.


### Build47 — frozen candidate bank observability

Observe three deterministic Build47 proposal tiers without changing production: exact Build43 production, deeper cells on the same selected side pairs, then lower-ranked side pairs. B/mild remains primary; B/angle informational. Improvement in tier 2 points to cell-depth pruning; improvement only in tier 3 points to side-pair ranking; no improvement points to basin generation/refinement.

### Build48 — proposal-only local projective refinement

Use the corrected Build47 extended bank only as a proposal source. Select at most two seeds per side-pair rank using proposal score, run bounded eight-coordinate local refinement on proposal folds, freeze the refined bank, then evaluate held-out/full-pilot qualification. B/mild is primary: determine whether the 34.049 px all-pair basin can converge toward a few-pixel mapping and authenticate without weakening gates. B/angle remains informational.


### Build49 — proposal-ranking observability

Freeze the Build47 extended bank and measure public proposal-only observables/ranks for every candidate. Determine where the B/mild oracle-nearest candidate falls under raw proposal and under top 2/4/6/8 per-pair selection, and whether fold agreement/tile consistency/pair or cell scores rank it materially better. No key or oracle may participate in blind ranking.


### Build50 — top-4-per-pair local refinement

Use the unchanged raw proposal ranking and retain up to four seeds per side pair so the Build49-observed B/mild rank-3 / 34.049 px basin is included without oracle guidance. Apply the same proposal-only local projective refinement as Build48, freeze the bank, then evaluate held-out qualification and diagnostic HMAC. Compare nested top2/top4 subsets from the same blind run. Production remains unchanged; B/angle remains informational.


### Build51 — local proposal-surface / refinement trajectory

Build51 is complete. For B/mild, the 34.049 px target seed ends at 43.168 px under the standard schedule, but the local stencil contains `corner-2-x +2`, which improves proposal by +0.006966 and independent oracle error by -1.607 px to 32.442 px. The result is `optimizer-opportunity`. B/angle has no better-both local point and remains `proposal-surface-misaligned` / informational. This result directly motivates Build52 rather than a proposal-score change.


### Build52 — fine restart / accepted-state retention

Build52 is complete. On the qualified Go 1.26.0 host, B/mild retains a best-oracle fine state at 31.747 px and a held-out-qualified state at 32.442 px, but no state authenticates; classification is `optimizer-partial-gain`. B/angle preserves no better-both fine state and is `optimizer-no-gain`. No Build52 change is promoted to production.

### Build53 — coupled pair escape

Build53 is complete. The qualified B/mild root emits four proposal-improving pair states, all four remain qualified, and the best post-hoc pair geometry reaches 31.842 px; no HMAC succeeds. B/angle is `pair-not-triggered`. See [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]].

### Build54 — post-pair continuation

Build54 is complete. B/mild retains 34 continuation states and reaches a held-out-qualified 30.539 px intermediate, but no state authenticates; B/angle is `continuation-not-triggered`. The trajectory exposes coordinate-order bias in the Gauss-Seidel continuation. See [[Build54 Post-Pair Continuation|Build54-Post-Pair-Continuation]].

### Build55 — continuation sibling stencil

Build55 is complete. On the qualified Go 1.26.0 host, B/mild target candidate 10 freezes 91 proposal-improving siblings and reaches a held-out-qualified 29.778 px state from its exact 30.539 px continuation parent while proposal improves `0.257772 -> 0.266832`; HMAC remains false. B/angle remains `sibling-not-triggered`. Across the complete blind banks, B/mild freezes 93 siblings (76 qualified, 0 authenticated) and B/angle freezes 106 (0 qualified, 0 authenticated). See [[Build55 Continuation Sibling Stencil|Build55-Continuation-Sibling-Stencil]].

## Historical Build58 question

Build57 has closed with a qualified 26.968 px B/mild continuation state and no HMAC. Build58 asks whether **coordinate order** still hides useful proposal-improving geometry after that continuation. Every retained Build57 continuation state receives the complete independent +/-1 px sibling stencil from the same frozen parent. No oracle, qualification or HMAC signal may guide sibling generation or retention. See [[Build58 Second-Pair Sibling Stencil|Build58-Second-Pair-Sibling-Stencil]].

