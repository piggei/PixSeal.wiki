# Build93 — Exact Protected Residue Reuse

Build93 is the **previous qualified smartphone baseline**, superseded by [Build98](Build98-Exact-Generation3-Fetch-Extension). It was selected from the completed Build92 profile and promoted after qualified Go 1.26.0 source/exactness/race gates, a strongly positive public benchmark, and two independent retained 9/9 physical semantic PASS runs. Build90 is now the previous qualified baseline.

## Why Build93

Build92 re-profiled the promoted Build90 runtime. Its low-overhead B/mild timing measured 109,620 ms deep total, including 33,460 ms protected decode. The separate CPU profile showed that decode was overwhelmingly repeated projective sampling: `experimentalV4PhoneBuild67DecodeSingle` accumulated 235.96 CPU-s, `experimentalV4ReadProtectedProjectiveMargins` 230.14 CPU-s, and `readProjectiveBlockValue` 228.66 CPU-s, while Build42 list decode accounted for only 5.81 CPU-s.

The historical decode path re-sampled the same protected projective grid for each attempted Robust, Balanced and Capacity profile even though the residue sums/counts depend only on the already-qualified homography and pixel plane.

## Single implementation change

Build93 samples the protected grid once per physical decode candidate into the same residue sums/counts historically reconstructed by `experimentalV4ReadProtectedProjectiveMargins`. It then derives profile-specific margins from that immutable local sample in unchanged order:

```text
Robust -> Balanced -> Capacity
```

Residue accumulation order, margin arithmetic and confidence arithmetic remain historical and bit-exact. The sample is candidate-local and is never reused across homographies.

## Security boundary

Build93 runs only after the Build90 geometry bank has been fully frozen and public-pilot qualification has completed. Residue reuse cannot affect geometry proposal/ranking/pruning or qualification.

The reuse decision is unconditional and does not use the secret key, payload, ECC result, HMAC result or message correctness. HMAC remains only the final authenticator and the first logical success remains authoritative.

Unchanged: encoder, Format-v4 wire format, public pilot, strength 48, geometry, ordered-parallel qualification, candidate order, Build66 ordered decode consumption, Hamming/list decoder, whitening/HMAC domains and all qualified thresholds.

## Public exactness and benchmark gates

Public tests require bit-exact margins/confidence against the historical reader, authenticated Robust/Balanced/Capacity equivalence, wrong-key/failure equivalence, complete Build90-vs-Build93 recovery semantic equality, one protected sampling pass per successfully sampled physical candidate, and a targeted eight-way shared-plane race PASS.

The qualified Go 1.26.0/i3-13100T benchmark measured:

| workload | historical mean | Build93 mean | speedup | reduction |
|---|---:|---:|---:|---:|
| single Capacity candidate | 44.439 ms/op | 10.236 ms/op | **4.341x** | **76.97%** |
| batch8 Capacity | 49.443 ms/op | 22.324 ms/op | **2.215x** | **54.85%** |

Exactness and targeted race tests passed; allocation counts were effectively unchanged.

## Physical qualification

Two independent Go 1.26.0 retained matrices completed with 9/9 semantic PASS.

| metric | run1 | run2 | mean |
|---|---:|---:|---:|
| full matrix elapsed | 839,352 ms | 649,960 ms | 744,656 ms |
| B/mild deep total | 97,913 ms | 75,704 ms | **86,808.5 ms** |
| B/mild geometry | 70,435 ms | 53,836 ms | 62,135.5 ms |
| B/mild qualification | 14,344 ms | 11,797 ms | 13,070.5 ms |
| B/mild decode | 12,878 ms | 9,879 ms | **11,378.5 ms** |
| B/angle deep total | 248,022 ms | 164,681 ms | 206,351.5 ms |

B/mild remains exactly `79,259 / 937 / 1,872 / 935 / 691 / 2,120,047`, physical/speculative `696/5`, HMAC/payload PASS, with `16,496` FoldScores and `21,114,880` successful block reads. In both runs Build93 executes exactly **696 protected sampling passes** and **2,086 profile derivations**.

B/angle remains `334,857 / 6,198 / 6,198 / 0`, expected REJECT, with `118,004` FoldScores and `151,045,120` reads (`149,370,664` success / `1,674,456` failed). It performs zero Build93 protected sampling because qualification yields no decode candidates.

The changed B/mild decode phase improves from Build92's Build90 measurement 33,460 ms to an 11,378.5 ms two-run mean: **2.941x faster / -65.99%**. B/mild deep recovery averages 86,808.5 ms versus the contemporaneous Build90 paired reference 118,104 ms: **1.361x / -26.50%**. B/angle geometry varies strongly across independent runs despite executing zero Build93 sampling, so those absolute timings are retained as host-drift evidence rather than attributed to Build93.

## Commands

Source/exactness/race:

```bash
make clean
make v4-build93-residue-reuse-test
```

Public benchmark:

```bash
make v4-build93-residue-reuse-benchmark
```

Retained requalification gate:

```bash
make v4-build93-phone-physical-test
```

The normal `v4-extract-phone` command now uses Build93. `v4-extract-phone-build93` is retained as an explicit Build93-pinned regression/requalification alias.

## Post-promotion integration — completed 2026-10-16

The normal command and explicit Build93 alias now delegate to the same retained qualified implementation. A separate qualified Go 1.26.0 source gate and nine-photo integration matrix passed through normal `v4-extract-phone`, preserving exact semantic telemetry and the B/mild `696/2,086` protected sampling/derivation invariants.

Metadata records `entrypoint=v4-extract-phone`, `gate_purpose=production-entrypoint-integration`, nine cases and the executable hash. Non-sensitive evidence is frozen in source `docs/qualified-baselines/build93-production-integration.tsv`. The current physical target writes `v4-phone private/build93-production-integration/`; this is wiring confirmation, not a third promotion-performance sample.

## Decision

**PROMOTED. Build93 is the current qualified smartphone baseline; Build90 is the previous qualified baseline.** [Build94](Build94-Qualified-Build93-Pipeline-Profiling) completed the required fresh profile. Build95 and [Build97](Build97-Gen4-Probe-Fetch-Extension) were subsequently not promoted, leaving the qualified baseline unchanged.
