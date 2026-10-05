# Format-v4 Build81 — exact luminance LUT

Build81 is an **equivalence-preserving performance candidate** over the qualified Build76 smartphone baseline. It follows the physically rejected Build80 local-luminance cache and targets the same measured hotspot without spatial cache preparation or fallback overhead.

## Why Build81 exists

Build79 showed that authoritative projective block reads consume 97.20% of sampled continuation4 FoldScore time on B/mild and 97.47% on B/angle. Build80 kept semantics exact but regressed performance: the retained physical run took 806,849 ms for the full matrix versus the Build76 two-run mean 758,102 ms (+6.4%). B/angle geometry rose from 183,806.5 ms to 211,148 ms (+14.9%) because 149,370,664 valid block reads fell back after a cache pre-pass, repeating mapping work.

Build81 therefore removes the block-local bounding rectangle, scratch cache and fallback entirely.

## Optimization

The original integer-source luminance expression is:

```text
.299*r + .587*g + .114*b - 128
```

For each 8-bit channel, Build81 precomputes the exact `float64` product for all 256 values:

```text
R[n] = .299 * float64(n)
G[n] = .587 * float64(n)
B[n] = .114 * float64(n)
```

The hot path then performs the same additions in the same order, followed by the unchanged bilinear interpolation and DCT accumulation. The three tables contain only 768 `float64` values, 6144 bytes in total. There is no geometry-dependent cache branch and no fallback.

## Scope

The LUT path is used **only by FoldScore calls inside generation-four continuation4**. Build81 leaves unchanged:

- Build75 ordered-parallel Build47 freeze;
- Build76 prefix1 and generation-two scheduling;
- Build73 generation-three pool;
- Build71 generation-four task order and ordered commit;
- single4 and pair4 scoring;
- proposal thresholds, seed depth and bank order;
- Build68 qualification-plane reuse;
- Build66 ordered protected-data decode;
- ECC, Hamming, whitening and HMAC semantics.

No secret key, payload, ECC, HMAC, oracle/reference data or timing result guides geometry.

## Exactness contract

Before physical qualification, Build81 requires:

1. all three 256-entry product tables to match direct multiplication bit-for-bit;
2. **all 16,777,216 RGB triplets** to reproduce the original luminance expression bit-for-bit;
3. LUT bilinear sampling to equal `samplePlaneLuminance` bit-for-bit;
4. LUT projective block values to equal the original block reader bit-for-bit;
5. LUT FoldScore to equal Build41 bit-for-bit;
6. continuation4 state/evaluation sequence to equal Build55 exactly;
7. the complete blind bank to equal Build76 in evaluation count, order, quad, homography, proposal and validation values.

The local Build81 regressions, complete package compile, `go vet`, CLI/buildinfo and targeted race check pass. Build76 remains the qualified authority until physical evidence is reproduced.

## Physical gate

```bash
make clean
make v4-build81-phone-luminance-lut-test
make v4-build81-phone-physical-test
```

Diagnostics are published atomically to:

```text
v4-phone private/build81-diagnostics/build81-phone-luminance-lut.tsv
v4-phone private/build81-diagnostics/build81-phone-luminance-lut.md
```

The gate requires the exact Build76 deep-case counters and historical outcomes. LUT telemetry is accounting-only: `block-success + block-failed == block-reads`; unlike the Build80 gate, it does not invent a requirement that a particular optimization branch must be taken.

A first 9/9 PASS with a material speedup is not sufficient for promotion: a second independent Go 1.26.0 physical run is required.
