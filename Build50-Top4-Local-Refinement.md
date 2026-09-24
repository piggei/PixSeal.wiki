# Build50 Top-4 Local Refinement

Build50 is a completed diagnostic checkpoint. **At that checkpoint, Build44 was the latest qualified milestone; Build55 was the active research snapshot at that checkpoint.** Production Build43/42 behavior is unchanged.

## Evidence entering Build50

The qualification-host Build49 run showed that the best known `B/mild` basin is already present in the corrected Build47 extended bank:

- oracle mean corner error: **34.049 px**;
- candidate: `top+left`, side-pair rank 3, all-pair-extension, cell rank 0;
- raw proposal rank: **3 within the side pair**, 17 globally;
- fold-min rank within pair: 7;
- balanced-fold rank within pair: 12;
- tile-consistency rank within pair: 13.

The raw proposal score therefore ranks this useful basin better than the alternative proposal-only observables measured in Build49. Build48 missed it because Build48 kept only the **top 2** proposal-ranked seeds per side pair.

`B/angle` remains informational: its oracle-nearest candidate is still about **5448 px** from the reference geometry even though it is also proposal rank 3 within its pair.

## Question

Does increasing only the **diagnostic seed depth** from top2 to top4 per side pair allow the known B/mild ~34 px basin to undergo the existing proposal-only local refinement and converge toward a geometry that passes held-out qualification and diagnostic HMAC?

Build50 does not change the proposal score and does not widen production search.

## Method

The ordering is fixed:

1. generate the corrected Build47 extended bank;
2. rank candidates within each side pair using the unchanged raw proposal score;
3. retain up to four seeds per pair;
4. refine all selected seeds using proposal tiles only;
5. freeze the complete refined bank;
6. evaluate held-out/public-pilot qualification;
7. run diagnostic single-candidate data/HMAC only for already-qualified candidates;
8. generate SIFT/reference oracle geometry only after both blind JSON files exist.

The secret key cannot create, rank, move or qualify geometry. Reference/SIFT evidence is strictly post-hoc.

## Exact top2/top4 comparison

Each selected seed records `seed_rank_within_pair`. The private report extracts two nested views from the same blind top4 run:

- `top2`: seed rank <= 2;
- `top4`: seed rank <= 4.

This makes the Build48-like top2 and Build50 top4 outcomes directly comparable without rerunning the geometry search.

## Commands

```bash
make v4-build50-phone-top4-refine-test
make v4-build50-phone-top4-refine-diagnostic
```

Private output belongs under `v4-phone private/build50-diagnostics/` and is never packaged.

## Decision gate

For `B/mild`:

- if the top4 row includes the ~34 px seed and local refinement reduces it materially toward a few pixels, especially with held-out/HMAC success, the refinement path remains promising;
- if the ~34 px seed is present but stays near 30–40 px after refinement, seed pruning is no longer the immediate bottleneck and the next work should examine refinement/proposal-surface reach;
- if qualification counts increase without better geometry, do not weaken qualification or production quorum merely to accept more candidates.

`B/angle` remains telemetry only.


## Qualification-host outcome

B/mild top4 included the expected 34.049 px rank-3 seed, but the nearest refined result moved to **43.168 px**. Pre/post held-out-qualified counts were 7/11 and HMAC remained 0. The nested top2 view stayed 46.202 -> 44.436 px with 4/7 qualified and HMAC 0. B/angle remained near 5.45 kpx and unauthenticated.

This closes the seed-depth hypothesis negatively and motivates Build51 local proposal-surface/trajectory observability.
