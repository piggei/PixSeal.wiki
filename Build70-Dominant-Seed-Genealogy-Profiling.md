# Build70 — Dominant Seed Genealogy Profiling

> **Status:** completed observability-only physical profile; semantic-equivalence PASS. **At this checkpoint Build68 remained the qualified smartphone baseline; it was later superseded by Build71 and Build73.**

The qualified Go 1.26.0 Build69 physical gate reproduced the complete Build68 semantic matrix and exposed a severe load imbalance in the seed-parallel geometry stage. The median seed remains below one second, but one branch consumes nearly the entire seed wall time: `B/mild` 168398/169014 ms, `B/angle` 693395/695422 ms and `control/mild` 358584/360285 ms.

## Goal

Determine **where inside the dominant seed genealogy** the expansion occurs before attempting intra-seed parallelism, caching or deduplication.

Build70 records:

- Build47 freeze evaluations separately from seed evaluations;
- dominant seed frozen index (the dominant seed is the maximum-evaluation seed; ties keep original seed order);
- dominant seed side-pair rank and rank within that pair;
- dominant seed elapsed time, evaluations and final-bank contribution;
- evaluations at baseline/root and each of four pair/continuation/sibling generations;
- retained state counts at the corresponding generations.

## Stage order

`max-seed-stage-evals` uses:

```text
baseline,roots,single1,pair1,cont1,sib1,
single2,pair2,cont2,sib2,
single3,pair3,cont3,sib3,
single4,pair4,cont4
```

`max-seed-stage-states` uses:

```text
roots,pair1,cont1,sib1,
pair2,cont2,sib2,
pair3,cont3,sib3,
pair4,cont4,final-bank
```

## Frozen behavior

Build70 does **not** change:

- public-pilot geometry evidence;
- proposal score or thresholds;
- seed selection, search bounds or keep counts;
- final bank content/order;
- Build68 qualification plane reuse;
- Build66 ordered protected-data decode;
- ECC/Hamming, whitening, HMAC or first-logical-HMAC semantics.

Secret key, payload, ECC and HMAC never guide the geometry profile.

## Commands

```bash
make clean
make v4-build70-phone-seed-genealogy-test
make v4-build70-phone-physical-test
```

Outputs:

```text
v4-phone private/build70-diagnostics/build70-phone-seed-genealogy.tsv
v4-phone private/build70-diagnostics/build70-phone-seed-genealogy.md
```

## Decision after the run

Build70 itself is not promotable. The physical profile decides whether Build71 should parallelize one genealogical generation, remove demonstrably duplicate implementation work, or profile even deeper. No pruning or reordering is justified by timing alone.

## Physical result — 2026-09-28

The Go 1.26.0 retained nine-photo gate passed exact semantic equivalence. `B/mild` dominant seed 67 (pair/rank 3/3) contributes 73922/79131 seed evaluations; `B/angle` dominant seed 98 (6/4) contributes 267775/334749. The exact generation-four region (`single4 + pair4 + continuation4`) contributes 41776 evaluations (56.5%) on dominant `B/mild` and 196641 (73.4%) on dominant `B/angle`, with 593 and 1363 independent `sibling3` inputs. This selects [[Build71 Ordered Generation-Four Parallel|Build71-Ordered-Generation4-Parallel]].
