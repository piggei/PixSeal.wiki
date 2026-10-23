> **Current status (2026-10-23): Build98 is the qualified smartphone baseline; Build93 is previous. Normal `v4-extract-phone` uses Build98 and its separate production integration passed 9/9.** Build98 changes only Generation3 scoring by reusing the qualified Build84 exact reader; Build90 qualification and Build93 protected-residue reuse remain intact. See [Build98](Build98-Exact-Generation3-Fetch-Extension). Earlier build-specific sections below describe historical checkpoints.

## Build86 measurement-to-candidate rule

Build84 was the qualified smartphone baseline at that checkpoint; Build90 later became qualified and is now previous; Build93 is current. Build85 re-profiled that promoted runtime before any new optimization was selected. The integrated profile attributed about 18.6% of CPU samples to the two DCT accumulation statements and Go 1.26.0 retained four cosine-table bounds checks there. Build86 therefore changes only DCT table-value load placement. It must preserve `(l*a)*b`, c23/c32 update order, the complete Build84 RGB/map/bilinear path and all downstream semantics exactly. The public whole-reader benchmark, not isolated DCT timing, decides whether a physical gate is justified.

## Build81 evidence chain

Build77 showed generation-four scheduling was already saturated; Build78 localized continuation4 time to FoldScore; Build79 localized ~97% of sampled FoldScore time to projective block reads. Build80 then falsified the local spatial-cache hypothesis on hardware: semantics stayed exact but runtime regressed. Build81 therefore tests a narrower hypothesis—remove only repeated RGB multiplications with exact scalar lookup tables, without changing mapping or introducing a fallback branch.

## Build80 evidence-to-implementation rule

Build79 is the measurement step and Build80 is the corresponding implementation experiment. Build79 measured projective block reads as ~97% of sampled continuation4 FoldScore time; Build80 may therefore optimize only that measured kernel. Exact geometry order, score values, bank/order and protected-data semantics are regression requirements. The local cache decision uses only public mapped block footprint and never timing, key, payload, ECC, HMAC or oracle/reference geometry. At that historical checkpoint, Build76 remained the qualified authority until repeated physical evidence could promote Build80; Build80 was ultimately rejected and Build84 is now qualified.

## Build73 qualified ordering rule

Build84 was the qualified smartphone baseline at that checkpoint; Build90 later became qualified and is now previous; Build93 is current. It preserves the qualified Build76 scheduling/search semantics and changes only exact continuation4 RGB fetch/address shape; Build76 itself altered only scheduling. It freezes all generation-three inputs using public geometry structure and exact original traversal order; task execution may finish out of order, but results must be stored by frozen task index and committed strictly by that index. The complete generation-three result bank is frozen before the qualified Build71 generation-four pool begins. Key, payload, ECC and HMAC remain downstream and cannot influence task creation, scheduling, ranking or commit order.

## Build72 profiling rule

Build72 is a measurement wrapper over qualified Build71. Prefix branch identity is selected by public geometry-evaluation count, not elapsed time or protected data. Fine-grained timings may perturb runtime and therefore cannot establish a performance promotion by themselves.

## Build71 ordering

Build71 preserves the public-only geometry evidence and exact Build64 operation set. It first runs every selected seed only through `sibling3`, stores all resulting hypotheses in exact seed/traversal order, freezes that task list, evaluates independent `single4 -> pair4 -> continuation4` subtrees in one bounded worker pool, stores each output by frozen task index, and concatenates strictly by that index. Only after the complete bank is frozen do unchanged Build68 qualification and Build66 ordered protected-data decode run. Task scheduling never reads key material, payload, ECC or HMAC.

## Build69 measurement-before-optimization rule

After Build68 qualification, geometry generation is the dominant remaining deep-recovery cost. Build69 deliberately profiles the exact qualified geometry computation before proposing an optimization. Timing may identify freeze cost, seed-work cost or load imbalance, but it must **not** drive geometry selection, ranking, pruning, score changes or threshold changes. Protected data, ECC, HMAC, known payload and reference/oracle geometry remain forbidden inputs to geometry decisions.

# Research Methodology

## Build70 ordering

Build70 uses exactly: Build47 public-proposal freeze -> unchanged top4-per-pair seed selection -> independent Build64 seed search with observational counters only -> results restored to original seed slots -> complete bank freeze -> Build68 held-out qualification using the reusable pixel plane -> Build66 ordered protected-data batches -> HMAC final authentication. The dominant seed is identified **after all seed branches complete** as the maximum public-work evaluation count (stable original-order tie break); its identity and stage counters cannot affect geometry generation, retention or ordering.


PixSeal's development process is intentionally conservative because geometry search can easily overfit a small physical corpus.

## 1. Separate geometry from authentication

The most important invariant is:

- public image structure and public pilot may determine geometry;
- secret key, payload/header contents, ECC result, CRC, and HMAC may not generate or rank geometry;
- HMAC is evaluated only after geometry is frozen.

This avoids turning authentication into a search oracle.

## 2. Proposal versus held-out evidence

A high aggregate pilot score can still represent a slightly wrong geometry. PixSeal therefore separates evidence used to **create** candidates from evidence used to **validate** them.

Build41 makes this especially explicit: two thirds of the public pilot generate and refine the shortlist, while one third is never sampled until the shortlist is frozen. Build43 preserves the same rule for its side-pair fallback: the complete candidate bank is frozen before held-out evidence is read.

## 3. Negative controls are first-class qualification data

The target behavior is always:

```text
control → REJECT
marked  → geometry qualifies
marked  → data decode
marked  → HMAC PASS
```

Thresholds are not tuned solely to maximize marked-image acceptance.

## 4. Private corpora are qualification sets, not training sets

The physical photographs and scans are deliberately kept private and out of release archives. Algorithms should express general structural assumptions rather than memorize nine captures or use reference originals in production decoding.

Reference-assisted geometry may be used offline as a scientific diagnostic to determine whether signal survives and where a blind stage is failing. Such a diagnostic is never counted as a blind PASS.

## 5. Change the limiting stage, not the whole system

The project repeatedly asks where failure occurs:

- no boundary / no basin → improve structural acquisition;
- correct global basin, residual helps held-out → improve residual estimation;
- stable pilot but a few protected-bit errors → investigate qualified ensemble/reliability aggregation;
- controls begin qualifying → stop and tighten geometry qualification;
- reference-assisted decode succeeds but blind decode fails → the data channel remains adequate; geometry is still the blocker.

## 6. Preserve qualified paths

New smartphone work must not regress the already-qualified scanner path, frozen v3 core, pilot identity, or earlier v4 checkpoints.

## 7. Record negative results

The source repository keeps an append-only research log so rejected experiments, threshold decisions, and dead ends are not silently repeated in later builds.


## 8. Control the build/image-decoder environment

Build43 qualification exposed a non-algorithmic confounder: Go 1.26 replaced `image/jpeg`, changing the raster obtained from identical JPEG bytes. Build44 resolves that confounder with a deterministic project-controlled JPEG decoder and physically qualifies Go 1.26.0. Toolchain changes remain experimental variables and must never be silently mixed with geometry changes.


### Build45 oracle separation

Build45 formalizes a two-run discipline for the remaining B cases: record the blind production result first, then—separately—allow a lab-only reference-assisted quadrilateral to test channel survivability. Oracle geometry, SIFT features, payload and HMAC can never create or rank production geometry candidates.


### Build46 post-qualification discipline

Build46 may inspect protected data/HMAC only after a Build43 geometry has already been generated, frozen and accepted by held-out public-pilot qualification. That result is diagnostic and cannot feed back into search. Reference geometry is generated only after the blind handoff JSON has been written and is used solely for post-hoc corner distance.

## Build48 ordering

Build48 preserves the strict evidence order: extended structural/public-pilot proposals -> proposal-only per-pair seed selection -> proposal-only local projective refinement -> freeze the complete refined bank -> held-out/full-pilot qualification -> optional diagnostic HMAC -> post-hoc oracle distance. Oracle/key/HMAC evidence cannot select or move geometry.


## Build49 ordering

Build49 uses: extended proposal generation -> freeze candidate geometry -> compute proposal-only observables/ranks -> freeze ranks -> annotate held-out/full-pilot qualification -> only after both blind image reports exist, compute the SIFT/reference oracle and post-hoc rank/error statistics. No secret key is accepted by the blind command.


## Build50 ordering

Build50 uses: corrected Build47 extended proposals -> unchanged raw-proposal rank within each side pair -> blind top4 seed retention -> proposal-only local projective refinement -> freeze complete refined bank -> held-out/full-pilot qualification -> diagnostic HMAC only for qualified candidates -> only after both blind reports exist, SIFT/reference oracle and top2/top4 post-hoc error comparison. Build48 remains frozen at top2.


## Build51 ordering

Build51 uses: corrected Build47 extended proposals -> unchanged raw-proposal top4 selection per side pair -> proposal-only exact coordinate-descent trace + deterministic local stencil -> freeze every generated geometry -> annotate held-out validation -> full-pilot qualification/HMAC only on original/final seed states -> only after both blind reports exist, generate SIFT/reference oracle geometry and compute local error/correlation summaries. Oracle/key/payload/ECC/HMAC evidence cannot create, rank or move geometry.


## Build52 ordering

Build52 uses: corrected Build47 extended proposals -> unchanged raw-proposal top4 selection per side pair -> generate the unchanged Build41 coarse-to-fine endpoint plus an independent proposal-only `2 -> 1 px` restart from every untouched seed -> retain every accepted restart intermediate state -> freeze the complete baseline/restart geometry bank -> annotate held-out/full-pilot qualification -> diagnostic HMAC only for qualified frozen states -> only after both blind reports exist, generate SIFT/reference oracle geometry and compute post-hoc error/classification. Oracle/key/payload/ECC/HMAC evidence cannot create, rank, move or retain geometry.


## Build53 ordering

Build53 uses: corrected Build47 extended proposals -> unchanged raw-proposal top4 selection per side pair -> proposal-only 2 px accepted-state root path -> complete +/-1 px single-coordinate locality probe at every root -> only for roots with zero single-coordinate proposal improvements, evaluate all 112 coupled +/-1 px two-coordinate combinations -> retain at most the top 8 proposal-improving pair states per root by proposal score -> freeze the complete root/pair geometry bank -> annotate held-out/full-pilot qualification -> diagnostic HMAC only for qualified frozen states -> only after both blind reports exist, generate SIFT/reference oracle geometry and compute post-hoc error/classification. Oracle/key/payload/ECC/HMAC evidence cannot create, trigger, rank, move or retain geometry.


Build59 preserves the established freeze barrier: all one-coordinate locality probes and coupled pair generation/ranking are proposal-only; qualification, HMAC and oracle are post-freeze annotations.

Build60 preserves the established freeze barrier: every third-pair continuation is generated, accepted and retained using proposal only; qualification, HMAC and oracle remain post-freeze annotations.


Build61 preserves the established freeze barrier: every post-third-pair sibling is generated and retained using proposal only from an identical frozen Build60 continuation parent; qualification, HMAC and oracle remain post-freeze annotations. Because Build60 first produced two non-target B/angle qualified continuation states, Build61 additionally treats whole-bank qualification rate as a control against search-expansion leakage.

## Build62 ordering

Build62 uses: complete frozen Build61 sibling bank -> proposal-only +/-1 px locality probe -> only for proposal-local siblings, bounded coupled two-coordinate +/-1 px fourth-pair escape -> proposal-only retention -> freeze complete B/mild+B/angle bank -> held-out/full-pilot qualification -> diagnostic HMAC only for qualified states -> SIFT/reference oracle post-hoc.

## Build63 ordering and recovery result

Build63 uses: complete frozen Build62 fourth-pair bank -> proposal-only 1 px coordinate-descent continuation from every retained fourth-pair state -> retain every accepted intermediate -> freeze the complete B/mild+B/angle continuation bank -> held-out/full-pilot qualification -> diagnostic HMAC only for qualified states -> SIFT/reference oracle post-hoc. The qualified host run produced the first authenticated B/mild recovery: 937 continuation states, 935 qualified, 1 HMAC-positive. B/angle remained 0/6198 qualified/HMAC. The HMAC-positive state was not the oracle-minimum state, reinforcing that oracle error is measurement only and never a selector.

## Build64 promotion ordering

Build64 is not another oracle-driven optimizer step. It preserves all qualified Build44 smartphone paths first. Only after those paths fail does the final fallback regenerate the bounded Build63-derived bank using public structure/proposal evidence only. The complete bank is frozen before any qualification or key-dependent work. Held-out/full-pilot qualification creates the eligible decode subset; the unchanged list decoder/HMAC is then attempted in deterministic bank order. Build64 production promotion required the full nine-photo physical matrix: controls reject, all previously required Build44 passes remain authenticated without invoking Build64, B/mild authenticates through Build64, and B/angle remains rejected. That gate passed under Go 1.26.0, so Build64 became the qualified smartphone baseline at that checkpoint; Build66 later superseded it with exact semantics.


## Performance-only promotion rule

Build65 establishes a distinct rule for performance refactors: concurrency may change scheduling but must not change the frozen geometry set, bank order, qualification order, decode order, thresholds or authentication result. A performance candidate is promoted only after semantic equivalence and useful same-host timing improvement are both demonstrated.


Build66 refines that rule for speculative parallel data work: physical evaluation may run ahead inside a bounded batch, but semantic consumption must remain strictly ordered. Any result after the first logical HMAC success is discarded from payload selection, max-confidence and logical counters. This keeps scheduling optimizations observationally equivalent to the qualified serial path.


### Build66 qualified result

The same-host Build66 gate demonstrates the promotion rule in practice: scheduling changed, semantics did not. Exact Build64/65 geometry/decode counters and outcomes were preserved, while B/mild improved 1.522x and the complete matrix improved 8.3%. Build66 became the qualified baseline for the next performance step and is now superseded by Build68.

### Build67 profiling rule

Build67 makes implementation cost observable without changing semantic evidence. Logical Build64 counters remain authoritative; physical Build67 counters may include speculative candidates from a Build66 batch but cannot affect selection or authentication. Stage timings are evidence for choosing a later implementation optimization, never evidence for changing score, threshold, geometry rank, ECC/Hamming behavior or HMAC semantics. Build66 remained the qualified baseline while Build67 profiling was evaluated.


### Build68 implementation-equivalence rule

Build68 is selected from measured Build67 evidence and changes implementation only. The full-pilot detector may consume an already-materialized `pixelPlane`, but residue accumulation, origin search, score arithmetic, thresholds, candidate order and authentication semantics must remain exact. The historical image-based detector remains available for direct equality tests. The private physical gate must pass semantic equivalence before any timing improvement is interpreted. Two independent Build68 physical gates later passed exact semantic equivalence and reproduced the qualification speedup, satisfying this rule; Build68 was promoted as the qualified baseline at that checkpoint; later Build71 and Build73 preserved its semantics and superseded it.

### Build75 ordered public-work scheduling rule

Build75 applies the same separation already qualified for later geometry/decode stages to the Build47 basin region. The complete basin task stream is frozen using public structure only before parallel execution. Workers may finish in any physical order, but proposal counting, `maxFrozen`, provenance and frozen-bank append occur strictly in the original tier/pair/cell traversal order. Secret key, protected data, ECC and HMAC are not visible to this scheduling decision. Build73 remains qualified until semantic equivalence and useful timing are reproduced independently.
## Build78 measurement rule

The dominant continuation4 call is selected by public evaluation count and original traversal order. Timing, oracle/reference geometry, protected data and HMAC cannot influence selection or geometry.



## Build79 FoldScore measurement rule

Build79 is measurement-only over qualified Build76. Every continuation4 FoldScore call contributes exact counters, but fine-grained timing is restricted to a deterministic 1/64 sample selected only from public traversal indices: `(gen4Task*131 + pairRank*17 + scoreOrdinal) mod 64 == 0`. The authoritative Build41 FoldScore is completed first. Only afterward is one successful sampled projective block replayed to time homography mapping, bilinear luminance sampling and DCT accumulation separately. Replay output is discarded and cannot affect score, geometry, bank order, qualification, protected-data decode or HMAC. Timing, secret data, oracle geometry and authentication never select search work or retained geometry.
