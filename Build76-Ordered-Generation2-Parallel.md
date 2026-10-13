# Build76 — ordered generation-two parallel recovery

## Status

Build76 is the **previous qualified generation-two smartphone baseline**, later superseded by Build84. It is an equivalence-preserving successor to Build75 and changes only public geometry scheduling.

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


## Qualification result

Two independent retained Go 1.26.0 runs passed exact 9/9 semantic equivalence.

| metric | run 1 | run 2 | mean | Build75 qualified mean |
|---|---:|---:|---:|---:|
| full matrix | 764,104 ms | 752,100 ms | **758,102 ms** | 836,722.5 ms |
| B/mild elapsed | 189,947 | 187,554 | **188,750.5** | 202,688.5 |
| B/mild geometry | 60,675 | 60,028 | **60,351.5** | 76,149 |
| B/angle elapsed | 228,044 | 225,582 | **226,813** | 251,578 |
| B/angle geometry | 184,577 | 183,036 | **183,806.5** | 209,554.5 |

B/mild remains exactly `79259 / 937 / 935 / 691 / 2120047`, physical decode `696`, speculative `5`, HMAC/payload PASS. B/angle remains `334857 / 6198 / 0`, REJECT. Build76 is therefore promoted; Build75 becomes the historical qualified ordered-basin milestone.

### Diagnostic publication hardening

The successful second run produced the complete Markdown matrix. A later interrupted invocation reused the same output path and truncated the TSV before finishing its first case. The finalized gate writes into a temporary sibling directory and only replaces the published diagnostics after the complete 9/9 gate passes. Failed or interrupted reruns therefore preserve the last complete artifact.
