# Build92 — Qualified Build90 Pipeline Profiling

Build92 is an **observability-only** checkpoint after the Build90 promotion. At this checkpoint the smartphone runtime remained exactly Build90; Build93 later superseded it. Build92 adds no decoder algorithm.

Build91 proved contemporaneously that Build90 reduces B/mild deep recovery by 29.89% and B/angle by 4.00%, while qualification improves 4.286x / 4.866x and unchanged geometry/decode remain comparable. That promotion invalidates pre-Build90 performance priorities, so Build92 measures the new qualified cost distribution before any Build93 optimization is chosen.

## Method

Build92 uses two separate measurement passes on retained `B/mild` and `B/angle`:

1. **timing pass** — unchanged Build90 with only the timers already present in qualified telemetry;
2. **CPU-profile passes** — later independent executions with `pprof` enabled only around Build90 deep recovery.

The timing pass reports geometry, freeze, prefix1, gen2, gen3, gen4, qualification, decode, worker/task counts, FoldScore/read workload and accounted/unaccounted residuals. CPU profiling produces flat/cumulative reports plus geometry-, qualification- and decode-focused reports and source-line listings for the principal Build90/Build84 functions.

The two passes are intentionally separated: CPU-profile overhead must never contaminate the authoritative stage-share timing row.

## Semantic gate

The same retained deep invariants frozen by Build91 are enforced. B/mild remains `79,259 / 937 / 1,872 / 935 / 691 / 2,120,047 / 696 / 5` with authenticated payload PASS and exact Build84 sampler workload. B/angle remains `334,857 / 6,198 / 6,198 / 0` with the exact read success/failure counts and expected reject.

Build90's targeted shared-`pixelPlane` race regression is also rerun.

## Commands

```bash
make clean
make v4-build92-qualified-pipeline-test
make v4-build92-qualified-pipeline-profile
```

Artifacts are written atomically to:

```text
v4-phone private/build92-profile/
```

Archive that actual directory with:

```bash
zip -r build92-profile.zip \
  'v4-phone private/build92-profile'
```

## Status

**Completed observability-only PASS.** The qualified Go 1.26.0 timing pass measured B/mild at 109,620 ms deep total (59,290 ms geometry, 16,644 ms qualification, 33,460 ms decode) and B/angle at 193,565 ms (191,762 ms geometry, 1,431 ms qualification, no decode). The B/mild CPU profile attributed 230.14 CPU-s cumulatively to `experimentalV4ReadProtectedProjectiveMargins` versus 5.81 CPU-s to Build42 list decode. This evidence selected [[Build93 Exact Protected Residue Reuse|Build93-Exact-Protected-Residue-Reuse]], which later passed qualification and superseded Build90.
