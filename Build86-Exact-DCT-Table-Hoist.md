# Build86 — exact DCT table hoist / bounds-check experiment

> **Status: exact / benchmark-negative / non-promoted.** Build84 remained the qualified smartphone baseline at that checkpoint; Build93 is now the current qualified smartphone baseline; Build90 is previous. No Build86 private physical gate was run.

Build86 tested one narrow Build85-selected hypothesis: hoist DCT cosine-table loads while preserving exact `(l*a)*b` arithmetic and c23/c32 accumulation order. Exactness gates passed on the qualified Go 1.26.0 host.

## Qualified-host benchmark

| Benchmark | Build84 | Build86 | Build86 delta |
| --- | ---: | ---: | ---: |
| front reader | 1348.4 ns/block | 1382.4 ns/block | +2.5% slower |
| mild reader | 1380.8 ns/block | 1513.0 ns/block | +9.6% slower |
| angle reader | 1425.4 ns/block | 1435.6 ns/block | +0.7% slower |
| isolated DCT | 65.588 ns/block | 71.166 ns/block | +8.5% slower |

The benchmark-first criterion failed, so Build86 stopped before the private corpus.

## Compiler lesson

Build84 showed four `IsInBounds` checks on the two DCT accumulation lines. Build86 moved/removed those inner checks but introduced checks on the hoisted row/column loads; reader inline cost also increased from 562 to 582. Fewer visible bounds checks did not mean faster generated code.

## Decision

Build86 is retained as negative compiler/performance evidence only. Build87 restores Build84 as the active runtime and profiles the remaining RGB/luminance/bilinear hot path.
