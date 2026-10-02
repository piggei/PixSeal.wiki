# Build73 — Ordered Generation-Three Parallel

> Status: **historical qualified smartphone milestone**, later superseded by Build75 and Build76. Promotion is supported by two independent retained Go 1.26.0 nine-photo runs with exact semantic equivalence and reproducible performance.

## Why Build73 exists

Build72 completed a Go 1.26.0 retained-corpus prefix profile without changing the qualified Build71 scheduler. The complete 9/9 matrix remained semantically identical. The new bottleneck is the third prefix generation:

| case | total prefix worker ms | `pair3 + cont3 + sib3` ms | share | dominant prefix seed ms | dominant late-gen3 ms | share |
|---|---:|---:|---:|---:|---:|---:|
| control/mild | 156234 | 80980 | 51.8% | 138912 | 80980 | 58.3% |
| B/mild | 89863 | 41319 | 46.0% | 72021 | 41319 | 57.4% |
| B/angle | 293120 | 194940 | 66.5% | 203169 | 149514 | 73.6% |

Build72 fine-grained timings are diagnostic, but the concentration is large and consistent enough to select a scheduling experiment.

## What changes

Build73 changes **only public-only scheduling**:

```text
Build47 freeze
    ↓
24 seed branches, exact Build64 search through sibling2
    ↓ barrier 1
freeze all sibling2 hypotheses in exact seed/traversal order
    ↓
one bounded global pool
single3 → pair3 → continuation3 → sibling3
    ↓ barrier 2
store by task index and commit strictly in frozen order
    ↓
qualified Build71 generation-four pool
single4 → pair4 → continuation4
    ↓ barrier 3
commit final bank strictly in original order
```

There are no nested pools. Only one bounded pool is active per phase.

## What does not change

Build73 does not change:

- Format-v4 wire format or encoder;
- locked pilot or strength 48;
- proposal score, validation score, search bounds or keep counts;
- geometry candidate set or final bank order;
- Build68 plane-reuse qualification;
- ECC/Hamming, whitening or HMAC domains;
- Build66 ordered candidate decode;
- first-logical-HMAC semantics;
- scanner Build37 or frozen Format-v3 behavior.

## Equivalence regression

A direct regression reconstructs one complete Build64 seed search as:

```text
Build73 prefix through sibling2
+ Build73 ordered generation three
+ Build71 ordered generation four
```

and compares evaluation count, bank size/order, quad, homography and proposal score element-by-element with `experimentalV4PhoneBuild64SeedBank`.

## Physical gate

Run on the qualified Go 1.26.0 host:

```bash
make clean
make v4-build73-phone-gen3-parallel-test
make v4-build73-phone-physical-test
```

Diagnostics:

```text
v4-phone private/build73-diagnostics/build73-phone-gen3-parallel.tsv
v4-phone private/build73-diagnostics/build73-phone-gen3-parallel.md
```

Correctness remained authoritative. Both independent retained Go 1.26.0 runs passed the complete 9/9 semantic gate.

## Qualification result

| metric | Build73 run 1 | Build73 run 2 | retained Build71 |
|---|---:|---:|---:|
| full matrix elapsed ms | 1,014,434 | 1,047,729 | 1,263,623 |
| B/mild elapsed ms | 250,790 | 247,690 | 282,958 |
| B/angle elapsed ms | 276,966 | 306,153 | 412,755 |
| B/mild geometry ms | 120,532 | 113,919 | 153,775 |
| B/angle geometry ms | 236,300 | 258,973 | 367,572 |

Across the two runs, full-matrix elapsed averages **1,031,081.5 ms** (~1.226x / -18.4% versus Build71), `B/mild` averages **249,240 ms** (~1.135x / -11.9%) and `B/angle` averages **291,559.5 ms** (~1.416x / -29.4%).

Semantic counters are unchanged: `B/mild` remains **79,259 / 937 / 935 / 691 / 2,120,047** with HMAC/payload PASS; `B/angle` remains **334,857 / 6,198 / 0** and REJECT. Controls and historical positives are unchanged.

**At this checkpoint Build73 was promoted as the qualified smartphone baseline.** Build71 becomes the historical qualified ordered-generation-four milestone; Build68 remains the historical qualified plane-reuse milestone; Build64 remains the deep-recovery semantic reference.
