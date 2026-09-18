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

## Current private strength-48 matrix

| Capture | Basin | Ensemble | Data decode | HMAC |
|---|---:|---:|---:|---:|
| control/front | no | 0 | no | REJECT |
| control/mild | no | 0 | no | REJECT |
| control/angle | no | 0 | no | REJECT |
| A/front | no | 0 | no | FAIL |
| A/mild | yes | 2 | yes | FAIL |
| A/angle | yes | 2 | yes | **PASS — `v4-b38-phone-a`** |
| B/front | yes | 2 | yes | **PASS — `v4-b38-phone-b`** |
| B/mild | no | 0 | no | FAIL |
| B/angle | no | 0 | no | FAIL |

The Build40 residual was attempted on A/mild, A/angle, and B/front but was not applied because held-out residual evidence did not justify it.

## What Build41 proves

Build41 satisfies the first staged smartphone milestone:

- all three controls reject;
- at least one A capture authenticates blind;
- at least one B capture authenticates blind.

It does **not** claim 6/6 marked robustness. Future work must broaden the accepted basin while preserving all three control rejections and the existing A/B physical PASS cases.

## Public and private gates

Public synthetic gate:

```sh
make v4-build41-phone-basin-test
```

Opt-in private physical gate:

```sh
make v4-build41-phone-physical-test
```

The physical images themselves are not distributed. See [Private Corpus Policy](Private-Corpus-Policy).
