## Build81 performance-candidate gate

Build76 remains the current qualified smartphone baseline. Build81 changes only continuation4 FoldScore RGB-to-luminance products and is protected by exhaustive RGB equality, bit-level sample/block/FoldScore tests, exact Build55 continuation equality and full Build81-vs-Build76 blind-bank equality.

```bash
make v4-build81-phone-luminance-lut-test
make v4-build81-phone-physical-test
```

The physical gate writes `v4-phone private/build81-diagnostics/build81-phone-luminance-lut.tsv` and `.md`. It publishes atomically after PASS and preserves a `build81-diagnostics-failed` directory on failure. Build76 remains authoritative until two independent Go 1.26.0 physical runs show exact 9/9 semantics and a material performance gain.

Build80 is not a qualification baseline: its physical run preserved semantics but regressed the full matrix by 6.4%, so the local-cache candidate was rejected.

## Build80 performance-candidate gate

Build76 remains the current qualified smartphone baseline. Build80 changes only continuation4 FoldScore block sampling and is protected by bit-level block/FoldScore regressions, exact Build55 continuation equality and full Build80-vs-Build76 blind-bank equality.

```bash
make v4-build80-phone-luminance-cache-test
make v4-build80-phone-physical-test
```

The physical gate writes `v4-phone private/build80-diagnostics/build80-phone-luminance-cache.tsv` and `.md`, publishes diagnostics atomically only after 9/9 PASS, and compares elapsed/geometry time with retained Build76 diagnostics when available. A second independent physical run is required before promotion.

## Current qualified smartphone baseline — Build76

Build76 is qualified after two independent retained Go 1.26.0 physical runs passed the complete 9/9 matrix with exact historical semantic counters.

```bash
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

Authoritative retained invariants include `B/mild` 79,259 geometry evaluations / 937 bank / 935 qualified / 691 logical decode / 2,120,047 logical list frames, physical decode 696 with 5 speculative candidates, and HMAC/payload PASS; `B/angle` remains 334,857 / 6,198 / 0 with REJECT. All controls reject and historical positive paths remain unchanged.

The two retained Build76 full-matrix elapsed results are 764,104 and 752,100 ms (758,102 ms mean), versus the qualified Build75 mean 836,722.5 ms.

## Research snapshots after Build76

Any later profiling/optimization snapshot must preserve Build76 as the authority until it independently passes the same semantic gate. Observability-only timing overhead is not itself a promotion criterion.

## Historical qualified milestones

- Build37: scanner recovery
- Build44: deterministic JPEG / smartphone milestone
- Build64: deep-recovery semantic baseline
- Build66: ordered-parallel decode
- Build68: qualification plane reuse
- Build71: ordered generation-four scheduling
- Build73: historical ordered generation-three + generation-four scheduling milestone
- Build75: historical ordered-parallel Build47 basin milestone
- Build76: **current** ordered generation-two parallel smartphone baseline


## Build74 completed observability gate

Build74 is closed as a 9/9 semantic-equivalence PASS. It remains non-promotable and supplied the evidence for Build75.

```bash
make clean
make v4-build74-phone-freeze-profile-test
make v4-build74-phone-physical-test
```

Diagnostics are written to `v4-phone private/build74-diagnostics/build74-phone-freeze-profile.tsv` and `.md`. Fine-grained timing is diagnostic only; Build76 remains authoritative.


## Build75 candidate gate

Build75 must preserve the exact Build73 9/9 semantic matrix and Build64/66/68 logical counters while changing only physical scheduling of the frozen Build47 basin task stream.

```bash
make clean
make v4-build75-phone-basin-parallel-test
make v4-build75-phone-physical-test
```

Diagnostics are written to `v4-phone private/build75-diagnostics/build75-phone-basin-parallel.tsv` and `.md`. The gate compares total/geometry time with retained Build73 and freeze/basin time with retained Build74. Build73 remained authoritative until Build75 performance was reproduced independently.

## Build76 gate

```bash
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

The Build76 gate compares against the retained Build75 timing reference and requires the exact historical deep telemetry. Two independent Build76 runs have now passed; Build76 is the qualified baseline. The finalized gate publishes diagnostics atomically only after the full 9/9 PASS.


## Build77 profiling gate

```bash
make v4-build77-phone-gen4-profile-test
make v4-build77-phone-physical-test
```

The gate requires the exact qualified nine-photo semantics. It writes `build77-phone-gen4-profile.tsv` and `.md` atomically only after a full PASS. Fine-grained timing is diagnostic only; Build76 remains qualified.
## Build78 profiling gate

```bash
make v4-build78-phone-continuation4-profile-test
make v4-build78-phone-physical-test
```

Build78 must preserve the exact nine-photo Build76 semantics. It is profiling-only and cannot be promoted from timing. Diagnostics are published atomically after PASS.



## Build79 profiling gate

```bash
make clean
make v4-build79-phone-foldscore-profile-test
make v4-build79-phone-physical-test
```

Build79 must preserve the exact qualified Build76 nine-photo semantics. It is observability-only and cannot be promoted from timing. Exact counters cover every continuation4 FoldScore call; a deterministic 1/64 public-index sample measures authoritative projective block-read time, and post-result replay separates `mapPoint`, bilinear luminance sampling and DCT accumulation. Diagnostics are staged and published atomically only after a complete 9/9 PASS.
