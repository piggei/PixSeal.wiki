# Build90 — Ordered Parallel Qualification

Build90 is an **earlier qualified smartphone baseline**, superseded by Build93 and then [Build98](Build98-Exact-Generation3-Fetch-Extension). It is selected directly from the completed Build89 full-pipeline profile.

## Why Build90

Build89 ran the unchanged qualified Build84 deep path over the retained nine-photo strength-48 matrix and passed 9/9 semantic equivalence. The two difficult B cases showed different bottlenecks:

| Case | Deep total | Geometry | Qualification | Decode | Bank | Qualified |
|---|---:|---:|---:|---:|---:|---:|
| B/mild | 149,504 ms | 58,976 ms | **61,193 ms** | 29,119 ms | 937 | 935 |
| B/angle | 193,441 ms | 186,352 ms | 6,867 ms | 0 ms | 6,198 | 0 |

On B/mild, serial qualification is 40.93% of deep recovery and is the largest single stage. The complete geometry bank is already frozen before this phase, and qualification uses only the immutable pixel plane, public pilot structure and each candidate's geometry.

## Exact scheduling change

Build90 leaves the Build84 geometry search and protected-data decode unchanged.

1. Build84 generates and freezes the complete geometry bank exactly as before.
2. A bounded worker pool evaluates the unchanged `experimentalV4PhoneBuild68Qualify` once per frozen candidate.
3. Each worker writes its result to the original bank index.
4. After all workers finish, a serial ordered-commit pass reconstructs evaluation totals and the accepted candidate list in exact bank order.
5. The existing ordered protected-data decode then runs unchanged.

No key, payload, ECC, HMAC result or correct-message knowledge can influence qualification scheduling, completion, pruning or order.

## Preserved invariants

Build90 does not change:

- encoder or Format-v4 wire format;
- public pilot, strength 48 or qualified thresholds;
- proposal/held-out/full-pilot arithmetic;
- bank contents or order;
- Build84 projective RGB reader;
- ECC/Hamming or whitening/HMAC domains;
- ordered decode candidate order, list-frame order or first-logical-HMAC semantics.

At the candidate stage Build84 remained the qualified baseline until Build90 passed all promotion gates; Build90 was later qualified and is now the previous baseline; Build93 is current.

## Concurrency safety

The shared `pixelPlane` is immutable after construction. Full-pilot detector accumulation arrays are local to each qualification call. The pre-sized result array gives each task one unique destination index. A targeted race test runs before benchmark review.

Low-overhead telemetry adds only qualification worker count, task count and evaluation count. No per-candidate timing probes are inserted.

## Benchmark-first gate

The public deterministic benchmark contains no private image, secret key, payload, ECC outcome or HMAC result.

- **High-pass:** 24 frozen public synthetic hypotheses reach the expensive full public-pilot detector. This models B/mild's 935/937 qualified shape.
- **Early-reject:** 512 hypotheses execute the unchanged validation read and then fail the proposal gate. This measures worker-pool overhead on short tasks.

Run:

```bash
make clean
make v4-build90-qualification-parallel-test
make v4-build90-qualification-benchmark
```

Artifacts are written to:

```text
v4-phone private/build90-benchmark/
├── build90-metadata.txt
├── build90-fixture-test.txt
├── build90-benchmark.txt
└── build90-race-test.txt
```

The qualified-host benchmark completed strongly positive, and three retained private physical matrices passed exact 9/9 semantics. Because cross-day geometry timing drifted materially against the older Build84 reference, the final decision was deferred to Build91 contemporaneous A/B profiling; that paired gate is now complete and promoted Build90.

## Physical evidence status

The physical target has been executed three times:

```bash
make v4-build90-phone-physical-test
```

All three runs are exact 9/9 semantic PASS. Runs 1 and 3 reproduce the qualification speedup strongly; run 2 is broadly host-degraded. Build91 contemporaneous AB/BA profiling was therefore used to isolate code effect from host drift and subsequently promoted Build90.

See also [[Build89 – Full Qualified Build84 Pipeline Profiling|Build89-Full-Qualified-Build84-Pipeline-Profiling]] and [[Build84 – Exact RGB Fetch / BCE|Build84-Exact-RGB-Fetch-Bounds-Check-Reduction]].


## Qualified-host benchmark and physical evidence — 2026-10-08

Go 1.26.0/i3-13100T public benchmark: high-pass 207.413 ms serial mean vs 48.429 ms parallel (**4.283x**); early-reject 111.935 vs 28.120 ms (**3.981x**). Targeted race gate PASS.

Three retained physical matrices are 9/9 semantic PASS. Qualification timing: run1 B/mild 14,013 ms / B/angle 1,515 ms; run2 27,985 / 3,336 ms during a broad host slowdown; run3 14,314 / 1,569 ms. Runs 1 and 3 reproduce the qualification speedup strongly, while Build91 contemporaneous AB/BA profiling resolves the cross-day timing ambiguity and confirms the promotion. See [[Build91 Paired Build84/Build90 Physical AB|Build91-Paired-Build84-Build90-Physical-AB]].

## Final qualification decision

Build91 contemporaneous AB/BA profiling passed semantically and reproduced the code-specific speedup in both orderings. Paired means were B/mild 168,444.5 -> 118,104 ms (-29.89%) with 4.286x faster qualification, and B/angle 220,870 -> 212,025.5 ms (-4.00%) with 4.866x faster qualification. Geometry and decode remained comparable inside pairs. Together with the public benchmark/race PASS and three independent full 9/9 semantic physical gates, this promotes Build90 as the current qualified smartphone baseline. Build84 becomes the previous qualified baseline; Build91 remains observability-only.
