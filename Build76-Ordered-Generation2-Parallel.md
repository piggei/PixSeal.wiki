# Build76 — ordered generation-two parallel recovery

## Status

Build76 is an **equivalence-preserving performance candidate** over the qualified Build75 smartphone baseline. Build75 remains the authority until Build76 reproduces the full physical matrix independently.

## Why this target

After Build75, the residual geometry critical path is no longer the Build47 freeze. On the retained second Build75 run:

| case | geometry | freeze | prefix2 | gen3 | gen4 |
|---|---:|---:|---:|---:|---:|
| B/mild | 76,556 ms | 23,251 ms | 21,876 ms | 10,243 ms | 20,958 ms |
| B/angle | 209,184 ms | 20,812 ms | 38,015 ms | 37,586 ms | 112,540 ms |

Gen3/gen4 already approach full eight-worker utilization. Prefix2 does not: B/mild accumulates about 39.2 s worker time for 21.9 s wall (~1.79x), and B/angle about 69.1 s for 38.0 s wall (~1.82x). Retained Build72 stage profiling shows that most of the dominant seed's prefix2 time is second-generation work (`single2 → pair2 → continuation2 → sibling2`).

## Scheduling rule

```text
exact per-seed prefix through sibling1
        ↓
freeze generation-two inputs in historical order
        ↓
one bounded global gen2 pool
        ↓
results stored by frozen task index
        ↓
commit in original order
        ↓
qualified gen3 pool (Build73)
        ↓
qualified gen4 pool (Build71)
```

Build75 ordered-parallel basin freeze is reused unchanged. No proposal score, threshold, pruning, candidate order, qualification, protected-data decode, ECC/Hamming, whitening or HMAC semantics change.

## Regression contract

Build76 must match Build75 exactly for geometry evaluation count, seed count, blind bank length/order, quad, homography, proposal and validation values on the direct synthetic reassembly regression. Physical completion order is never semantic order.

## Physical gate

```bash
make clean
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

Diagnostics:

```text
v4-phone private/build76-diagnostics/build76-phone-gen2-parallel.tsv
v4-phone private/build76-diagnostics/build76-phone-gen2-parallel.md
```

Correctness is authoritative. Build75 stays qualified until a materially faster Build76 result is reproduced by a second independent retained run.
