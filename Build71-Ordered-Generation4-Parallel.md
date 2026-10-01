# Build71 — Qualified Ordered Generation-Four Parallel Baseline

> **Status:** **historical qualified smartphone milestone**, later superseded by Build73. Promotion was supported by two independent retained Go 1.26.0 nine-photo runs with exact semantic equivalence and reproducible performance.

## Why Build71 exists

Build69 and Build70 localized the post-Build68 geometry bottleneck to a dominant seed and, within that seed, to the exact fourth-generation region `single4 + pair4 + continuation4`. That region contributes 56.5% of dominant-seed evaluations on `B/mild` and 73.4% on `B/angle`, fed by 593 and 1363 independent `sibling3` inputs.

## Scheduling design

Build71 changes **scheduling only**:

```text
24 selected seeds
      ↓
bounded parallel prefix through sibling3
      ↓
freeze all sibling3 inputs in exact seed/traversal order
      ↓
one bounded global worker pool
      ↓
single4 → pair4 → continuation4
      ↓
store each result by frozen input index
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
- Build48 seed selection/order;
- proposal/validation score arithmetic or thresholds;
- root/pair/continuation/sibling search operations;
- search bounds or keep counts;
- geometry evaluation set;
- final bank contents/order;
- Build68 qualification and pixel-plane reuse;
- Build66 candidate-stable decode batches;
- ECC/Hamming, whitening or HMAC domains;
- first-logical-HMAC semantics.

Secret key, payload, ECC and HMAC never schedule or rank geometry.

## Exact semantic evidence

Both retained physical runs preserve the deep cases exactly:

| case | evals | bank | qualified | logical decode | logical frames | result |
|---|---:|---:|---:|---:|---:|---|
| control/front | 18,021 | 26 | 0 | 0 | 0 | REJECT |
| control/mild | 117,609 | 810 | 6 | 6 | 18,432 | REJECT |
| control/angle | 21,203 | 11 | 0 | 0 | 0 | REJECT |
| B/mild | 79,259 | 937 | 935 | 691 | 2,120,047 | HMAC/PAYLOAD PASS |
| B/angle | 334,857 | 6,198 | 0 | 0 | 0 | REJECT |

`A/front`, `A/mild`, `A/angle` and `B/front` remain authenticated through their earlier qualified paths.

## Two-run performance evidence

| metric | Build68 reference | Build71 run 1 | Build71 run 2 | mean |
|---|---:|---:|---:|---:|
| B/mild geometry | 242,405 ms | 150,469 ms | 153,775 ms | 152,122 ms |
| B/mild command | 362,286 ms | 277,693 ms | 282,958 ms | 280,325.5 ms |
| B/angle geometry | 839,049 ms | 352,838 ms | 367,572 ms | 360,205 ms |
| B/angle command | 857,452 ms | 396,068 ms | 412,755 ms | 404,411.5 ms |
| full 9-photo matrix | 1,902,847 ms | 1,233,478 ms | 1,263,623 ms | 1,248,550.5 ms |

Mean improvement versus Build68 is about **1.524x / -34.4%** for the full matrix, **1.292x / -22.6%** on `B/mild`, and **2.120x / -52.8%** on `B/angle`.

Generation-four parallel scaling is close to ideal on the eight-worker qualification host: the first run compresses 147,565 ms cumulative worker time into 18,586 ms wall time on `B/mild` (~7.94x), and 918,031 ms into 115,083 ms on `B/angle` (~7.98x).

## Regression guarantee

A direct unit regression reconstructs one complete seed as `Build71 prefix + ordered generation-four outputs` and compares it with `experimentalV4PhoneBuild64SeedBank` for exact evaluation count, bank size/order, quad, homography and proposal score. Race detection covers the shared read-only `pixelPlane`.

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

## Decision

**Build71 was promoted as the qualified smartphone baseline at that checkpoint and was later superseded by Build73.** Build68 remains the historical qualified plane-reuse milestone; Build66 remains the historical qualified ordered-parallel milestone; Build64 remains the deep-recovery semantic reference. The next performance research must profile the remaining prefix through `sibling3` before changing it.
