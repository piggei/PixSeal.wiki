# Smartphone Recovery

The current Format-v4 research frontier is **blind smartphone recovery from printed strength-48 carriers**.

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

Qualified Build43 matrix (reproduced unchanged by Build44 on **Go 1.26.0**):

| Capture | Qualified path | HMAC |
|---|---|---:|
| control/front | reject before authenticated data | **REJECT** |
| control/mild | reject before authenticated data | **REJECT** |
| control/angle | reject before authenticated data | **REJECT** |
| A/front | Build43 side-pair geometry → Build42 data path | **PASS — `v4-b38-phone-a`** |
| A/mild | Build41 geometry → Build42 qualified-bank/list decoder | **PASS — `v4-b38-phone-a`** |
| A/angle | direct Build41 path | **PASS — `v4-b38-phone-a`** |
| B/front | direct Build41 path | **PASS — `v4-b38-phone-b`** |
| B/mild | informational reject | REJECT |
| B/angle | informational reject | REJECT |

The required Build43 physical gate is therefore controls 3/3 reject plus PASS for A/front, A/mild, A/angle and B/front. B/mild/B-angle remain research cases.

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

Build44 remains the qualified smartphone baseline. Build45 targets `B/mild` diagnostically before any new production tuning. `make v4-build45-phone-diagnostic` records Build41 state, all six Build43 side-pair scores, frozen/qualified counts, Build42 list activity and HMAC outcome. `make v4-build45-phone-oracle-diagnostic` is lab-only and may use SIFT/reference geometry solely to isolate channel capacity. The preliminary oracle authenticates both B/mild and B/angle, so strength/ECC/HMAC are not reopened. See [[Build45 Phone Failure Decomposition|Build45-Phone-Failure-Decomposition]].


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

The qualified Go 1.26.0 host closes Build52. B/mild is `optimizer-partial-gain`: the 34.049 px seed has a retained best-oracle state at 31.747 px and a retained held-out-qualified state at 32.442 px, but no state authenticates. B/angle is `optimizer-no-gain`. Build44 remains the latest qualified milestone. See [[Build52 Fine Restart Optimizer|Build52-Fine-Restart-Optimizer]].

## Build53 research status

B/mild remains primary. Build53 keeps the same top4 seeds and proposal score, retains proposal-only 2 px roots, and identifies roots with no proposal-improving individual +/-1 px move. Only those proposal-defined coordinate-local roots receive a bounded coupled +/-1 px two-coordinate scan (112 combinations, top 8 proposal-improving states retained). The complete geometry bank is frozen before held-out/full-pilot qualification; HMAC remains downstream and SIFT/reference geometry remains post-hoc. See [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]].


## Build54: post-pair accepted-state continuation

The qualified Build53 host run confirms `pair-qualified-gain` for B/mild: four coupled proposal-improving pair states remain qualified and the best post-hoc pair state reaches 31.842 px, but HMAC remains false. The B/angle target is `pair-not-triggered`. Build54 continues every retained pair state with bounded 1 px proposal-only coordinate descent and keeps every accepted intermediate. The whole continuation bank is frozen before qualification/HMAC; SIFT/reference remains post-hoc. See [Build54 Post-Pair Continuation](Build54-Post-Pair-Continuation).
