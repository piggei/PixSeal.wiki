# Roadmap

## Current baseline: Build93 exact protected-residue reuse

Build93 is the current qualified smartphone baseline. It preserves Build90 geometry and ordered-parallel qualification and changes only protected-data sampling after qualification. Qualified Go 1.26.0 exactness/race and public benchmark gates passed; two independent retained 9/9 physical semantic gates then passed. B/mild two-run mean deep total is 86,808.5 ms versus the Build90 paired 118,104 ms (**-26.50%**), and protected decode is 11,378.5 ms versus Build92 Build90 33,460 ms (**2.941x / -65.99%**).

## Completed research through Build97

- [x] Build93 promotion complete; Build90 becomes previous qualified baseline.
- [x] Close normal Build93 command integration with a separate Go 1.26.0 9/9 semantic PASS on 2026-10-16.
- [x] Complete [Build94](Build94-Qualified-Build93-Pipeline-Profiling) source/profile gates and re-measure the qualified pipeline: B/angle geometry is 99.05% of deep wall time and Gen4 is 106,635 ms.
- [x] Test the exact Build95 luminance-plane hypothesis; reject it after insufficient/order-sensitive retained gains with 121.57 MiB additional memory.
- [x] Complete [Build96](Build96-Gen4-Retained-Bottleneck-Profiling) retained CPU/memory profiling; close the luminance-plane branch.
- [x] Test [Build97](Build97-Gen4-Probe-Fetch-Extension) exact single4/pair4 reader reuse with no image-sized allocation: source/race and public Gen4 -6.66% PASS.
- [x] Preserve historical continuation counters and separate Build97 probe counters after the first retained attempt exposed accounting contamination.
- [x] Complete two corrected independent retained AB/BA semantic PASS runs; close Build97 without promotion because performance is not repeatable.

## Requirements for the next qualified successor

- Use Build93 as the current semantic/performance baseline; Build92 stage shares predate the qualified decode improvement.
- Select one bounded change from measured evidence. Preserve Build90 ordered qualification, Build84 exact reader behavior and Build93 residue reuse outside that change.
- Keep the rejected Build95 plane and Build97 Gen4 probe-fetch branches closed unless new independent evidence justifies reopening them.
- Preserve bit-exact outputs, bank/order and historical telemetry; append new counters in a separate namespace.
- Review source/race, repeated public benchmarks and retained contemporaneous comparisons before opening a full promotion campaign.
- Require two independent complete Go 1.26.0 nine-photo semantic PASS runs and repeatable material performance evidence before superseding Build93.

See [Testing and Qualification](Testing-and-Qualification), [Build93](Build93-Exact-Protected-Residue-Reuse) and [Build97's final decision](Build97-Gen4-Probe-Fetch-Extension).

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

Build84 is closed as a successful historical qualification: public Go 1.26.0 reader benchmark +5.81% / +7.00% / +7.37% on front/mild/angle, followed by two independent exact 9/9 physical runs at 748,902 / 746,902 ms. It superseded Build76 at that checkpoint; Build90 and then Build93 later superseded it.


### Build93 promotion complete

Build93 passed source/exactness/race, public benchmark and two independent retained 9/9 physical semantic gates. It remains the current qualified baseline; Build90 is previous. The required fresh profile completed as Build94, and Build95–97 did not change the qualified runtime.
