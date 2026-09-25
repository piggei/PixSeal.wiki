# Build65 — deterministic seed-parallel deep recovery

Build65 was a **performance-only candidate** built on the qualified Build64 smartphone baseline. It changes only how the already-independent deep-recovery seed branches are scheduled.

The Format-v4 encoder, locked pilot, strength 48, proposal score, geometry bounds, held-out qualification, protected-data/list decode, ECC/Hamming, whitening/HMAC domains, thresholds, quorums and fallback ordering remain unchanged.

## What changes

Build64 selects up to 24 proposal-ranked seeds: top4 independently for each of six side-pair ranks. After that frozen seed selection, every seed branch is independent until the final geometry bank is concatenated.

Build65 therefore:

1. performs Build47 freeze + Build48 seed selection exactly as Build64;
2. schedules the selected seed branches concurrently;
3. stores each branch result in the original seed slot;
4. waits for all workers;
5. concatenates branches in original Build64 seed order;
6. runs unchanged Build64 qualification and protected-data/HMAC decoding serially.

Worker count is `min(GOMAXPROCS, number of seeds)`. `GOMAXPROCS=1` therefore gives the serial scheduling form of the same Build65 path.

## Determinism / freeze barrier

Build65 may not prune, deduplicate, reorder or rescore geometry. Parallel scheduling must not leak qualification, key, payload, ECC or HMAC evidence into geometry generation.

```text
Build64 proposal-only frozen seed bank
        ↓
parallel independent seed branches
        ↓
reassemble in original seed order
        ↓
complete geometry-bank FREEZE
        ↓
unchanged held-out/full-pilot qualification
        ↓
unchanged protected-data/list decode
        ↓
HMAC authentication
```

## Exact equivalence gate

The retained Build38 physical corpus has deterministic qualified Build64 deep-recovery telemetry. Build65 must reproduce it exactly:

| image | seeds | geometry evals | bank | qualified | decode candidates | list frames | expected |
|---|---:|---:|---:|---:|---:|---:|---|
| control/front | 24 | 18021 | 26 | 0 | 0 | 0 | reject |
| control/mild | 24 | 117609 | 810 | 6 | 6 | 18432 | reject |
| control/angle | 24 | 21203 | 11 | 0 | 0 | 0 | reject |
| B/mild | 24 | 79259 | 937 | 935 | 691 | 2120047 | authenticate `v4-b38-phone-b` |
| B/angle | 24 | 334857 | 6198 | 0 | 0 | 0 | reject |

The four existing fast authenticated paths must still return before deep recovery.

## Telemetry

Build65 keeps the qualified semantic `build64-recovery:` line and adds only scheduling telemetry:

```text
build65-parallel: attempted=true workers=N order=seed-stable
```

The physical gate also records elapsed milliseconds per image so correctness and performance remain separate questions.

## Commands

```sh
make v4-build65-phone-parallel-test
make v4-build65-phone-physical-test
```

The subsequent host run proved exact semantic equivalence but not a sufficiently rigorous/useful performance case, so Build64 remained the qualified baseline.

## Host result

The qualified Go 1.26.0 host run passed the complete nine-photo equivalence gate. Every deep fallback reproduced the exact Build64 seed/evaluation/bank/qualification/logical-decode/list-frame counts and all payload/HMAC outcomes. The host used eight seed workers.

Build65 is closed as **equivalence-proven but not promoted**. The Build64 qualification artifact did not record matched per-image `elapsed_ms`, and the Build65 B/mild run still required 828036 ms while logically evaluating 691 candidates / 2,120,047 list frames. At that Build65 checkpoint, Build64 remained the qualified baseline. Build66 therefore preserves this seed-parallel bank and tests ordered-parallel protected-data decode.


## Subsequent status

Build66 later preserved this exact seed-parallel bank, added deterministic ordered-parallel protected-data decode, passed the same-host equivalence gate, and was promoted as the current qualified baseline.
