# Build71 — Ordered Generation-Four Parallel Scheduling

> **Status:** active equivalence-preserving performance candidate. **Build68 remains the current qualified smartphone baseline.**

Build70 passed the complete retained Go 1.26.0 nine-photo semantic-equivalence gate and identified a precise public-only scheduling opportunity rather than a need for geometry retuning.

## Physical evidence selecting Build71

| case | seed evals | dominant seed | pair/rank | dominant evals | dominant share | `sibling3` inputs | generation-four evals | gen4 share |
|---|---:|---:|---|---:|---:|---:|---:|---:|
| control/front | 17901 | 93 | 5/2 | 12782 | 71.4% | 33 | 2864 | 22.4% |
| control/mild | 117483 | 98 | 5/4 | 112978 | 96.2% | 666 | 57120 | 50.6% |
| control/angle | 21075 | 64 | 3/1 | 6962 | 33.0% | 10 | 800 | 11.5% |
| B/mild | 79131 | 67 | 3/3 | 73922 | 93.4% | 593 | 41776 | 56.5% |
| B/angle | 334749 | 98 | 6/4 | 267775 | 80.0% | 1363 | 196641 | 73.4% |

Generation four is the exact existing `single4 -> pair4 -> continuation4` subtree. Each `sibling3` input is independent and uses only the frozen public pilot/proposal machinery.

## Scheduling design

Build71 preserves the Build64 search exactly but introduces two deterministic scheduling barriers:

```text
24 selected seeds
      ↓
bounded parallel prefix through sibling3
      ↓
freeze all sibling3 inputs in exact seed/traversal order
      ↓
one bounded global worker pool
      ↓
single4 -> pair4 -> continuation4 per frozen input
      ↓
results stored by frozen input index
      ↓
strict original-index concatenation
      ↓
complete bank FREEZE
      ↓
unchanged Build68 qualification plane reuse
      ↓
unchanged Build66 ordered protected-data decode
      ↓
HMAC final authentication only
```

The global generation-four pool deliberately avoids nested worker pools. CPUs released by short seed prefixes can therefore assist the runaway branch without oversubscription.

## Frozen behavior

Build71 does **not** change:

- Build47 freeze;
- Build48 seed selection or seed order;
- proposal score, validation score or thresholds;
- root/pair/continuation/sibling search operations;
- search bounds or keep counts;
- geometry evaluation set;
- final bank contents or ordering;
- Build68 qualification and pixel-plane reuse;
- Build66 candidate-stable decode batches;
- ECC/Hamming, whitening or HMAC domains;
- first-logical-HMAC semantics.

Secret key, payload, ECC and HMAC never schedule or rank geometry.

## Regression guarantee

A direct unit regression reconstructs one complete seed as:

```text
Build71 prefix + ordered generation-four outputs
```

and compares it with `experimentalV4PhoneBuild64SeedBank` for exact evaluation count, bank size, bank order, quad, homography and proposal score. Build71 also has a race-detector regression because all workers share one read-only `pixelPlane`.

## Commands

```bash
make clean
make v4-build71-phone-gen4-parallel-test
make v4-build71-phone-physical-test
```

Outputs:

```text
v4-phone private/build71-diagnostics/build71-phone-gen4-parallel.tsv
v4-phone private/build71-diagnostics/build71-phone-gen4-parallel.md
```

## Promotion rule

Build68 remains qualified until Build71 reproduces the full 9/9 physical semantic matrix and every Build64 logical counter exactly. Timing is evaluated only after correctness. A useful speedup must then be reproduced before any promotion.
