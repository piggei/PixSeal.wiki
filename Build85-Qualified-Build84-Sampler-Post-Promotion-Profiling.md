# Build85 — qualified Build84 sampler post-promotion profiling

> **Status: observability-only.** Build84 remained the qualified smartphone baseline at that checkpoint; Build93 is now the current qualified smartphone baseline; Build90 is previous. Build85 changes no runtime recovery algorithm and therefore does not require a physical qualification matrix.

Build84 successfully changed the RGB address/bounds-check shape inside continuation4 FoldScore projective block reads and was promoted after two independent Go 1.26.0 9/9 physical PASS runs. Because that optimization changed the cost distribution inside the reader, the pre-Build84 Build83 profile is no longer authoritative for choosing the next optimization.

Build85 therefore re-profiles the **qualified Build84 reader itself** before any Build86 candidate is selected.

## Public deterministic workload

The measurement reuses the public 1632x1632 deterministic Build83 RGB fixture and fixed front/mild/angle-like homographies. No private photo, secret key, payload, ECC result, HMAC outcome, reference/oracle geometry, or expected message selects work.

The fixture first verifies:

- Build84 block-reader output remains bit-exact with the historical reader on the benchmark origins;
- the prepared per-sample representation used by stage benchmarks reproduces historical bilinear luminance bit-for-bit.

## Measurements

Repeated `testing.B` measurements cover:

- complete qualified Build84 block reader: front, mild and angle;
- 64 `homography.mapPoint` calls per block-equivalent operation;
- projected-sample bounds/floor/clamp and row/x byte-address formation;
- prepared exact RGB fetch + four luminance conversions + bilinear interpolation;
- DCT accumulation for one 8x8 block.

The isolated stages are diagnostic and are not assumed to sum perfectly to the integrated reader.

A longer CPU profile is also collected for the angle-like qualified Build84 reader, together with:

- pprof top;
- line-level pprof listing for `experimentalV4PhoneBuild84ReadProjectiveBlockValue`;
- Go 1.26.0 compiler inlining/BCE evidence for the qualified reader.

## Commands

```bash
make clean
make v4-build85-qualified-sampler-test
make v4-build85-qualified-sampler-profile
```

The profile is published atomically under:

```text
v4-phone private/build85-profile/
```

## Qualified-host result

Both Build85 gates passed on the qualified 13th Gen Intel Core i3-13100T host with Go 1.26.0. The qualified Build84 reader measured mean values of 1384.6 / 1462.4 / 1441.2 ns/block on front/mild/angle. The isolated angle decomposition measured about 211.68 ns/block for 64 `mapPoint` calls, 251.2 ns for address/floor/clamp, 491.68 ns for prepared RGB fetch + luminance + bilinear interpolation, and 64.53 ns for DCT accumulation.

The integrated CPU profile was used for candidate selection. Line-level attribution assigned 3.55 s + 1.11 s = 4.66 s, about 18.6% of total CPU samples, to the two DCT accumulation statements in the qualified Build84 reader. `homography.mapPoint` was only about 5.80% cumulative in the integrated profile. Go 1.26.0 BCE diagnostics also retained four `IsInBounds` checks on the two cosine-table accumulation lines.

Build85 closed as **profiling PASS / observability-only** and selected Build86 exact DCT table hoist / BCE reduction as a benchmark-first experiment. Build86 later passed exactness but regressed the qualified-host reader/DCT benchmarks, so it was closed without a physical gate. Build84 remained qualified at that checkpoint and Build87 profiled the remaining RGB/luminance/bilinear path; Build90 was later qualified and is now the previous baseline; Build93 is current.

## Decision rule

Build85 is closed. The Build86 experiment it selected is also closed benchmark-negative. Build87 is observability-only and restores the qualified Build84 runtime. Any later Build88 candidate must be selected from Build87 evidence, derive from Build84 or a proven Build84-equivalent path, and repeat the exactness -> benchmark -> two-run physical promotion discipline.
