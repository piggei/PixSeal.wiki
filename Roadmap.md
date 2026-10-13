## Current baseline: Build93 exact protected-residue reuse

Build93 is the current qualified smartphone baseline. It preserves Build90 geometry and ordered-parallel qualification and changes only protected-data sampling after qualification. Qualified Go 1.26.0 exactness/race and public benchmark gates passed; two independent retained 9/9 physical semantic gates then passed. B/mild two-run mean deep total is 86,808.5 ms versus the Build90 paired 118,104 ms (**-26.50%**), and protected decode is 11,378.5 ms versus Build92 Build90 33,460 ms (**2.941x / -65.99%**).

## Build94 next work — re-profile the qualified Build93 baseline

- [x] Build93 promotion complete; Build90 becomes previous qualified baseline.
- [ ] Re-profile Build93 before selecting any Build94 optimization; Build92 stage shares predate the Build93 decode reduction.
- [ ] Preserve Build90 ordered qualification, Build84 exact reader behavior and Build93 residue reuse unless fresh evidence justifies one isolated change.
- [ ] Keep the exhausted Build80-88 reader micro-optimization line closed without new evidence.
- [ ] Require exact semantics plus two independent retained Go 1.26.0 physical PASS runs for any runtime candidate that would supersede Build93.

See [[Build93 Exact Protected Residue Reuse|Build93-Exact-Protected-Residue-Reuse]] and [[Build92 Qualified Build90 Pipeline Profiling|Build92-Qualified-Build90-Pipeline-Profiling]].

## Previous baselines

Build90 is the previous qualified ordered-parallel qualification baseline and remains the direct semantic/performance predecessor for Build93. Build84 is the earlier qualified exact RGB-fetch baseline; Build76 is an earlier qualified scheduler reference. See [[Build90 Ordered Parallel Qualification|Build90-Ordered-Parallel-Qualification]], [[Build91 Paired Build84/Build90 Physical AB|Build91-Paired-Build84-Build90-Physical-AB]], and [[Build84 Exact RGB Fetch / Bounds Check Reduction|Build84-Exact-RGB-Fetch-Bounds-Check-Reduction]].

## Closed: Build82 specialized exact inline sampler

At the Build82 checkpoint, Build76 remained the **qualified smartphone baseline** after two independent retained Go 1.26.0 nine-photo gates passed exact semantic equivalence; Build84 later superseded it. Build81 is closed as **semantic PASS / non-promoted**: both physical runs preserved the complete qualified workload, but the performance gain was not material or repeatable.

The qualified Go 1.26.0 inliner reports:

```text
samplePlaneLuminance     cost 348 > budget 80
homography.mapPoint      cost 88  > budget 80
readProjectiveBlockValue cost 263 > budget 80
```

Build82 therefore tests one isolated hypothesis: remove the outer `samplePlaneLuminance` helper call/structure only in continuation4 FoldScore projective block reads by incorporating its exact body into a specialized reader. `homography.mapPoint` remains unchanged so the build has one attributable optimization. No LUT, cache, bounding rectangle, fallback, projective recurrence, pruning or semantic shortcut is introduced.

Before any physical timing can matter, Build82 must pass bit-exact reader/FoldScore tests, Build55 continuation state/evaluation equality, complete Build76 blind-bank equality, and all inherited regression gates. Promotion requires **two independent Go 1.26.0 9/9 physical runs** with exact qualified counters and a material, repeatable speedup.

See [[Build76 Ordered Generation-Two Parallel|Build76-Ordered-Generation2-Parallel]], [[Build81 Exact Luminance LUT|Build81-Exact-Luminance-LUT]], and [[Build82 Specialized Exact Inline Sampler|Build82-Specialized-Exact-Inline-Sampler]].

## Closed evidence chain

- **Build77:** generation-four pool already nearly saturated.
- **Build78:** continuation4 worker time is ~99.9% FoldScore.
- **Build79:** projective block reads are ~97% of sampled continuation4 FoldScore time.
- **Build80:** exact local luminance cache preserved semantics but regressed physically; rejected.
- **Build81:** exact RGB-product LUT passed semantics twice but showed no repeatable speedup; not promoted.
- **Build82:** semantic PASS x2 / non-promoted; exact helper-structure experiment closed after non-repeatable timing.


## Build84 — exact RGB fetch / bounds-check reduction — promoted

Build84 is closed as a successful qualification: public Go 1.26.0 reader benchmark +5.81% / +7.00% / +7.37% on front/mild/angle, followed by two independent exact 9/9 physical runs at 748,902 / 746,902 ms. It supersedes Build76 as the current qualified smartphone baseline.


### Build93 promotion complete

Build93 passed source/exactness/race, public benchmark and two independent retained 9/9 physical semantic gates. It is the current qualified baseline; Build90 is previous. Build94 must start with a fresh qualified Build93 profile.
