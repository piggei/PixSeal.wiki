# Build66 — deterministic ordered-parallel protected-data decode

Build66 is the **historical qualified ordered-parallel smartphone milestone**, built from the qualified Build64 recovery semantics and later superseded by Build68. It keeps the semantically equivalent Build65 seed-parallel blind geometry scheduling and moves the next experiment to the expensive protected-data decode stage.

The Format-v4 encoder, locked pilot, strength 48, proposal score, geometry bounds, qualification, ECC/Hamming, whitening/HMAC domains, thresholds, quorums and fallback ordering remain unchanged.

## Why Build66

The qualified-host Build65 gate passed exact Build64 semantic equivalence on the complete retained nine-photo matrix. B/mild still logically tries **691 qualified candidates / 2,120,047 list frames** and required **828036 ms** in that run. Because the historical Build64 qualification artifact did not record matched per-image timing, Build65 is not promoted. At the end of Build65, Build64 therefore remained the qualified baseline.

## Ordered-parallel decode

Build66 keeps Build65's seed-parallel blind bank exactly, freezes the complete bank, and qualifies every candidate in unchanged Build64 order. Only the already-qualified protected-data candidate loop changes scheduling.

Candidates are evaluated in bounded batches of `min(GOMAXPROCS, qualified_candidates)`. Each batch may execute concurrently, but results are consumed strictly in original Build64 candidate order.

```text
Build65 proposal-only seed-parallel bank
        ↓
reassemble in exact Build64 order
        ↓
complete bank FREEZE
        ↓
unchanged serial qualification
        ↓
qualified candidate batch 0 ─┐
qualified candidate batch 1  │ physical parallelism
...                           ┘
        ↓
consume results in original Build64 order
        ↓
first logical HMAC success wins
```

If the winning batch contains candidates after the first logical HMAC success, those candidates may have performed speculative physical work, but their results are discarded and may not affect payload selection, max-confidence or logical telemetry.

## Exact semantic gate

Build66 must reproduce the qualified Build64 deep-recovery values exactly:

| image | seeds | geometry evals | bank | qualified | logical decode candidates | logical list frames | expected |
|---|---:|---:|---:|---:|---:|---:|---|
| control/front | 24 | 18021 | 26 | 0 | 0 | 0 | reject |
| control/mild | 24 | 117609 | 810 | 6 | 6 | 18432 | reject |
| control/angle | 24 | 21203 | 11 | 0 | 0 | 0 | reject |
| B/mild | 24 | 79259 | 937 | 935 | 691 | 2120047 | authenticate `v4-b38-phone-b` |
| B/angle | 24 | 334857 | 6198 | 0 | 0 | 0 | reject |

The existing fast A/front, A/mild, A/angle and B/front paths must still return before deep recovery.

## Telemetry

Build66 keeps:

```text
build64-recovery: ...
build65-parallel: attempted=true workers=N order=seed-stable
```

and adds:

```text
build66-decode-parallel: attempted=true workers=N order=candidate-stable-batches
```

A fallback with zero qualified candidates reports `workers=0` for Build66 decode scheduling.

## Commands

```sh
make v4-build66-phone-parallel-decode-test
make v4-build66-phone-physical-test
```

If the retained Build65 matrix is present, the Build66 report includes Build65 `elapsed_ms` and per-image `speedup_vs_build65`. Timing is informational and separate from correctness.

The same-host gate satisfied both promotion conditions; Build66 superseded Build64 at that checkpoint and was later superseded by Build68.


## Qualified host result — 2026-09-25

The complete retained nine-photo Go 1.26.0 gate passed with exact Build64/65 semantic equivalence. B/mild remained `937/935/691/2120047` for bank/qualified/logical-decode/logical-list-frame counts and authenticated exact `v4-b38-phone-b`; B/angle remained `6198/0` and rejected.

On the same host used for Build65, B/mild improved from **828036 ms** to **544038 ms** (**1.522x**, **-34.3%**). The complete matrix improved from **2372255 ms** to **2175687 ms** (**1.090x**, **-8.3%**). The qualification artifact used the qualified decoder before a packaging-only correction renamed the accidentally generated `build65-phone-matrix.*` files to `build66-phone-matrix.*`; runtime semantics are unchanged.

**Decision at the Build66 checkpoint:** Build66 was promoted as the qualified smartphone baseline; Build68 later superseded it after exact two-run equivalence and reproducible qualification improvement.
