# Roadmap

## Current baseline: Build98

[Build98](Build98-Exact-Generation3-Fetch-Extension) is qualified; Build93 is previous. Promotion and the separate normal-command 9/9 integration are closed. Final documentation closure verified the existing integration evidence on 2026-10-23; it did not repeat promotion or change the algorithm.

## Current research: Build99 observability only

[Build99](Build99-Qualified-Build98-Pipeline-Profiling) completed source and retained timing/CPU-profile gates with exact telemetry. It measures unchanged Build98; no new algorithm is promoted.

## Next research step

- Implement a separate Build100 candidate limited to ordered-parallel scoring of the six fixed public side pairs in freeze. The measured serial function costs 12.29 / 10.27 CPU-s; no speedup is assumed.
- Preserve the geometry freeze, deterministic bank/order, historical counters and additive Build98 Gen3 counters before accepting evidence.
- Preserve per-pair score arithmetic, original-index commit and stable tie order, then prove whole-bank/recovery equivalence. Build95 and Build97 remain rejected.
- For a later runtime candidate require exactness, targeted race, repeated same-session benchmark, retained comparison and two independent full Go 1.26.0 9/9 physical gates before promotion.

## Previous baselines

Build93 remains the qualified predecessor and protected-residue reuse layer. Build90 supplies ordered-parallel qualification and Build84 the exact RGB reader. Build94/96 were observability-only; Build95/97 were not promoted. Their historical evidence remains available under [Development History](Development-History).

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

Build93 passed source/exactness/race, public benchmark and two independent retained 9/9 physical semantic gates. It became qualified at that checkpoint; Build98 later superseded it. The required fresh profile completed as Build94, and Build95–97 did not change the qualified runtime.
