# Build72 — Prefix-Stage Profiling over Qualified Build71

> **Status:** observability-only research snapshot. **At this checkpoint Build71 remained the qualified smartphone baseline; Build73 later superseded it.**

Build71 qualification removed the fourth-generation runaway critical path while preserving exact Build68 semantics. The remaining measured geometry bottleneck is the prefix through `sibling3`, especially on `B/angle`. Build72 profiles that prefix before any new scheduling or implementation change.

## Exact stage order

Build72 wraps the existing Build71 prefix calls with timers/counters only:

```text
0  baseline
1  roots
2  single1
3  pair1
4  continuation1
5  sibling1
6  single2
7  pair2
8  continuation2
9  sibling2
10 single3
11 pair3
12 continuation3
13 sibling3
```

The profile reports total evaluations and cumulative worker time by stage across all selected seeds, plus min/median/max prefix seed duration and min/max evaluations/output count.

It also selects the **maximum-evaluation prefix seed** deterministically, using original seed order as the stable tie break, and reports:

- seed index;
- side-pair rank;
- rank within pair;
- total prefix evaluations;
- number of frozen `sibling3` outputs;
- elapsed time;
- per-stage evaluations;
- per-stage state counts;
- per-stage elapsed milliseconds.

The identity is based on evaluation count, not runtime, so scheduler noise cannot change which branch is described.

## Preserved semantics

Build72 retains the complete qualified Build71 path:

```text
Build47 freeze
  ↓
Build48 seed selection
  ↓
Build71 bounded prefix workers through sibling3
  ↓
freeze generation-four inputs in exact order
  ↓
Build71 global gen4 pool
  ↓
strict original-index commit
  ↓
Build68 qualification plane reuse
  ↓
Build66 ordered decode
  ↓
HMAC final authentication only
```

Build72 changes no score, threshold, bound, keep count, bank, ordering, qualification, ECC/Hamming, whitening/HMAC domain, candidate order or first-HMAC rule. Protected data never guides geometry.

## Why timing is not a promotion metric

Fine-grained `time.Now()/Since` calls are intentionally inserted around each prefix operator invocation. Build72 wall time therefore includes profiling overhead and must not be compared as an optimization candidate. Correctness/equivalence is authoritative; the timing distribution is used only to choose a later Build73 target.

## Commands

```bash
make clean
make v4-build72-phone-prefix-profile-test
make v4-build72-phone-physical-test
```

Outputs:

```text
v4-phone private/build72-diagnostics/build72-phone-prefix-profile.tsv
v4-phone private/build72-diagnostics/build72-phone-prefix-profile.md
```

## Decision rule

Build71 stays qualified. Build72 should only justify a later implementation experiment if the returned public-only profile identifies a clear prefix critical region. Do not add pruning or protected-data-guided early exit.

## Retained Go 1.26.0 result — 2026-09-28

The complete nine-photo gate passed exact Build71 semantic equivalence. Fine-grained timings remain diagnostic only, but the work distribution clearly selects the next scheduling target:

| case | prefix worker ms | pair3+cont3+sib3 ms | share | dominant prefix seed ms | dominant late-gen3 ms | share |
|---|---:|---:|---:|---:|---:|---:|
| control/mild | 156234 | 80980 | 51.8% | 138912 | 80980 | 58.3% |
| B/mild | 89863 | 41319 | 46.0% | 72021 | 41319 | 57.4% |
| B/angle | 293120 | 194940 | 66.5% | 203169 | 149514 | 73.6% |

`B/mild` remains 79,259 / 937 / 935 / 691 / 2,120,047 with HMAC/payload PASS; `B/angle` remains 334,857 / 6,198 / 0 and REJECT. Build72 is therefore closed as semantic-equivalence PASS and target-selection complete. Build73 applies ordered generation-three scheduling without pruning or retuning. See [[Build73 Ordered Generation-Three Parallel|Build73-Ordered-Generation3-Parallel]].
