# Format-v4 Build75 — ordered-parallel Build47 basin generation

## Status

Build75 is a **historical qualified smartphone milestone**, superseded by Build76 after two independent Build76 qualification runs. Two independent retained Go 1.26.0 physical runs passed exact 9/9 semantic equivalence and reproduced the performance gain over Build73.

## Why this target

Build74 passed 9/9 with exact semantics and showed that Build47 freeze is dominated by basin generation:

| case | freeze ms | pair score ms | cells ms | basin ms | tasks |
|---|---:|---:|---:|---:|---:|
| control/front | 54,945 | 11,024 | 742 | 42,956 | 16 |
| control/mild | 55,203 | 11,118 | 738 | 43,126 | 16 |
| control/angle | 62,086 | 13,403 | 701 | 47,749 | 16 |
| B/mild | 61,776 | 13,120 | 710 | 47,712 | 16 |
| B/angle | 55,501 | 10,656 | 785 | 43,836 | 16 |

The fixed stream is 4 production, 4 depth and 8 all-pairs tasks. Individual task durations are relatively even, making this region a strong bounded-parallel candidate.

## Scheduling rule

Build75 preserves the historical logical stream:

```text
structural / plane / pair score / stable rank / cells
        ↓
freeze basin tasks in exact Build47 traversal order
        ↓
one bounded worker pool
        ↓
results stored by original task index
        ↓
proposal count + maxFrozen + provenance commit
strictly in original task order
        ↓
qualified Build73 scheduler and downstream recovery
```

Physical completion order cannot influence ranking or frozen-bank order.

## Frozen invariants

No change is allowed to pair ranking, cell generation, basin algorithm, tier order, proposal/validation thresholds, `maxFrozen`, seed selection, Build73 prefix2/gen3/gen4 scheduling, Build68 plane reuse, Build66 candidate order, ECC/Hamming, whitening or HMAC semantics.

A direct regression requires exact equality against historical Build47 for pair scores, proposal count, frozen bank size/order, tier/cell provenance, quad, homography and proposal score.

## Physical gate

```bash
make clean
make v4-build75-phone-basin-parallel-test
make v4-build75-phone-physical-test
```

Diagnostics:

```text
v4-phone private/build75-diagnostics/build75-phone-basin-parallel.tsv
v4-phone private/build75-diagnostics/build75-phone-basin-parallel.md
```

The report compares wall/geometry time with retained Build73 and freeze/basin time with retained Build74. Correctness is authoritative; promotion is complete after two independent retained runs reproduced exact semantics and the performance gain.

## Qualified result

Two independent retained Go 1.26.0 runs passed the full nine-photo gate with exact Build73 semantics.

| metric | run 1 | run 2 | mean |
|---|---:|---:|---:|
| full matrix | 821,193 ms | 852,252 ms | 836,722.5 ms |
| B/mild elapsed | 199,287 ms | 206,090 ms | 202,688.5 ms |
| B/angle elapsed | 251,207 ms | 251,949 ms | 251,578 ms |
| B/mild basin wall | 10,504 ms | 9,988 ms | ~4.66x vs Build74 |
| B/angle basin wall | 9,467 ms | 9,687 ms | ~4.58x vs Build74 |

The two-run full-matrix mean is ~1.252x faster than the retained Build73 reference (about -20.1%). B/mild improves ~18.2% and B/angle ~17.8%. B/mild remains exactly `79259 / 937 / 935 / 691 / 2120047`, physical decode `696`, speculative `5`, HMAC/payload PASS; B/angle remains `334857 / 6198 / 0`, REJECT. Build75 was the qualified smartphone baseline at this checkpoint and is now the historical ordered-basin milestone superseded by Build76.
