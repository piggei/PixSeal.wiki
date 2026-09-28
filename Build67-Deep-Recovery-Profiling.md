# Build67 — deep-recovery profiling

Build67 is an **observability-only research snapshot** built directly on the then-qualified Build66 smartphone baseline. Build66 remained the qualified baseline during profiling; Build68 later superseded it after qualification.

Build67 changes no Format-v4 encoder field, locked pilot, strength, proposal score, search bound, qualification threshold, ECC/Hamming rule, whitening/HMAC domain, fallback order, candidate order, or first-HMAC behavior.

## Purpose

Build66 materially reduced the decode-bound `B/mild` case, but the retained run still required 544038 ms. Before another optimization is introduced, Build67 measures where the remaining deep-recovery cost is actually spent.

The new profile separates:

- Build65 seed-parallel blind geometry wall time;
- unchanged second pixel-plane preparation wall time between frozen geometry and qualification/decode;
- unchanged serial qualification wall time;
- Build66 ordered-parallel protected-data decode wall time;
- summed worker time spent sampling projective protected-data margins;
- summed worker time spent in deterministic list/Hamming/HMAC evaluation;
- logical decode/list-frame work from physical work actually executed by the parallel batches;
- speculative candidates already running after the first logical HMAC winner inside the winning batch.

## Semantics remain Build66

```text
proposal-only Build65 seed-parallel bank
        ↓
reassemble exact Build64 order
        ↓
complete bank freeze
        ↓
serial qualification
        ↓
Build66 candidate-stable batches
        ↓
consume exact Build64 order
        ↓
first logical HMAC success
```

The Build64 telemetry remains the authoritative logical view. Build67's additional physical counters may include speculative work, but that work cannot affect payload selection, max-confidence semantic telemetry, or authentication order.

## Telemetry

Build67 keeps the existing lines:

```text
build64-recovery: ...
build65-parallel: attempted=true workers=N order=seed-stable
build66-decode-parallel: attempted=true workers=N order=candidate-stable-batches
```

and adds:

```text
build67-profile: attempted=true total-ms=... geometry-ms=... plane-prep-ms=... qualification-ms=... decode-wall-ms=... physical-decode-candidates=... speculative-candidates=... physical-profiles=... physical-list-frames=... sampling-worker-ms=... list-worker-ms=...
```

`sampling-worker-ms` and `list-worker-ms` are summed worker times, so they may exceed decode wall time when candidates run concurrently.

## Required semantic matrix

Build67 must reproduce the qualified Build66 outcomes and the exact Build64 deep counters:

| image | evals | bank | qualified | logical decode | logical list frames | result |
|---|---:|---:|---:|---:|---:|---|
| control/front | 18021 | 26 | 0 | 0 | 0 | reject |
| control/mild | 117609 | 810 | 6 | 6 | 18432 | reject |
| control/angle | 21203 | 11 | 0 | 0 | 0 | reject |
| B/mild | 79259 | 937 | 935 | 691 | 2120047 | authenticate `v4-b38-phone-b` |
| B/angle | 334857 | 6198 | 0 | 0 | 0 | reject |

A/front, A/mild, A/angle and B/front must still return through their historical paths before Build64/65/66/67 deep telemetry appears.

## Commands

```bash
make v4-build67-phone-profile-test
make v4-build67-phone-physical-test
```

The private physical gate writes:

```text
v4-phone private/build67-diagnostics/build67-phone-profile.tsv
v4-phone private/build67-diagnostics/build67-phone-profile.md
```

If a Build66 matrix is available, its elapsed time is shown only as an informational comparison. Build67 is **not promoted** based on timing.

## What happens next

The retained `B/mild` profile chooses the Build68 implementation target:

- list worker time dominant → optimize deterministic list/Hamming/HMAC implementation;
- sampling worker time dominant → optimize projective margin sampling and buffer reuse;
- plane preparation material → test exact pixel-plane reuse instead of rebuilding the same raster;
- qualification time dominant → optimize the existing qualification implementation without threshold/order changes;
- geometry time dominant → optimize allocation/caching inside the exact Build64/65 search;
- material speculative suffix → test a scheduling-only reduction of wasted physical work while retaining strict logical order.

No Build68 algorithm change should be selected before the Build67 physical profile is available.


## Returned host result

The retained Go 1.26.0 gate has now completed with semantic PASS on all nine cases. On B/mild the profile reports 631733 ms deep total: 288049 ms geometry, 272 ms one-time post-freeze plane preparation, 307583 ms qualification and 35828 ms ordered decode wall. Logical telemetry remains 937 bank / 935 qualified / 691 decode candidates / 2120047 list frames; physical decode executed 696 candidates, only 5 speculative. Summed list/Hamming/HMAC worker time is only 7061 ms.

This evidence selected **Build68 qualification pixel-plane reuse** as the next experiment. See [[Build68 Qualification Plane Reuse|Build68-Qualification-Plane-Reuse]].
