# Build69 — Geometry Generation Profiling

> **Status:** completed observability-only profile; semantic-equivalence gate **PASS**. **At this checkpoint Build68 remained the qualified smartphone baseline; it was later superseded by Build71 and Build73.**

Build69 begins only after Build68 was promoted from two independent Go 1.26.0 retained-corpus runs. Build68 removed the repeated full-pilot qualification plane construction; the remaining deep-recovery runtime is now dominated by blind geometry generation, especially on `B/angle`.

## Physical result — 2026-09-28

The retained Go 1.26.0 nine-photo gate passed exact semantic equivalence. The seed-parallel region is strongly load-imbalanced:

| case | freeze ms | seed wall ms | max seed ms | max/seed-wall | max seed evals / total geometry evals | max seed bank / final bank |
|---|---:|---:|---:|---:|---:|---:|
| control/front | 66981 | 40108 | 38572 | 96.2% | 12782 / 18021 | 26 / 26 |
| control/mild | 75176 | 360285 | 358584 | 99.5% | 112978 / 117609 | 810 / 810 |
| control/angle | 61116 | 17667 | 17182 | 97.3% | 6962 / 21203 | 9 / 11 |
| B/mild | 56083 | 169014 | 168398 | 99.6% | 73922 / 79259 | 937 / 937 |
| B/angle | 54826 | 695422 | 693395 | 99.7% | 267775 / 334857 | 5486 / 6198 |

The median seed duration is only 660–893 ms. Increasing the number of top-level seed workers therefore cannot remove the critical path. This result selects [[Build70 Dominant Seed Genealogy Profiling|Build70-Dominant-Seed-Genealogy-Profiling]].

## Goal

Measure the existing geometry path before attempting another optimization. Build69 asks whether the cost is primarily:

- the historical Build47 freeze stage;
- the 24 independent seed branches;
- strong seed-to-seed load imbalance;
- or broadly distributed work inside every seed.

It does **not** change the search.

## Frozen behavior

Build69 preserves exactly:

- Format-v4, strength 48 and the locked public pilot;
- Build64 geometry objective, search bounds, moves, seed set, retained states and bank order;
- Build65 original-seed-slot parallel reassembly;
- complete-bank freeze before qualification;
- Build68 qualification plane reuse and thresholds;
- Build66 ordered parallel protected-data decode;
- ECC/Hamming, whitening/HMAC and first-logical-HMAC semantics;
- all historical fallback ordering and scanner/Format-v3 behavior.

No key, payload, ECC, HMAC result, known message or reference/oracle geometry may guide geometry timing, ranking, pruning or stopping.

## New telemetry

The CLI emits one additional line on deep-fallback cases:

```text
build69-geometry-profile: attempted=true plane-prep-ms=... freeze-ms=... seed-wall-ms=... seed-worker-ms=... seed-min-ms=... seed-median-ms=... seed-max-ms=... seed-min-evals=... seed-max-evals=... seed-min-bank=... seed-max-bank=...
```

The existing Build64/65/66/68 lines remain the authoritative semantic counters.

## Qualification commands

On the qualified Go 1.26.0 host:

```bash
make clean
make v4-build69-phone-geometry-profile-test
make v4-build69-phone-physical-test
```

Expected outputs:

```text
v4-phone private/build69-diagnostics/build69-phone-geometry-profile.tsv
v4-phone private/build69-diagnostics/build69-phone-geometry-profile.md
```

The gate must reproduce controls 3/3 reject; A/front, A/mild, A/angle and B/front pass; B/mild pass with the exact qualified `79259 / 937 / 935 / 691 / 2120047` logical telemetry; and B/angle reject with `6198 / 0`.

## Decision after the run

Build69 is not promoted. The returned profile established extreme load imbalance and therefore selected Build70 as a deeper dominant-seed genealogy profiler. A timing result alone never justifies new scoring, pruning or geometry heuristics.
