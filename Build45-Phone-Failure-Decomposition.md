# Build45 Phone Failure Decomposition

Build45 is a completed diagnostic checkpoint. At that checkpoint, Build44 was the latest qualified smartphone milestone; Build55 was the active research snapshot at that checkpoint.

No production watermark or decoder rule changes in Build45. Format-v4, strength 48, the locked public pilot, data mapping, Hamming/ECC, whitening/HMAC, Build37 scanner recovery, Build42 data/list recovery, Build43 side-pair geometry and Build44 deterministic JPEG ingest are frozen while the remaining `B/mild` failure is decomposed.

## Primary question

`B/mild` is the Build45 target. `B/angle` remains informational.

The diagnostic labels a failed blind decode according to the stage where the unchanged path stops:

- `geometry` — no usable blind geometry reaches acceptance;
- `qualification` — proposal/frozen geometry exists but fewer than two candidates survive held-out/public-pilot qualification;
- `data-channel` — geometry is accepted but protected-data/HMAC recovery fails;
- `recovered` — normal production authentication succeeds.

Run:

```bash
make v4-build45-phone-diagnostic
```

This writes private JSON/TSV/Markdown telemetry under `v4-phone private/build45-diagnostics/`.

## What is recorded

The diagnostic exposes Build41 direct acceptance and qualified-bank size, the complete six-pair Build43 proposal-only ranking, frozen and held-out-qualified counts, Build42 bank/ensemble/list-frame activity and final HMAC outcome. These are observations only; no diagnostic value changes production search or ranking.

## Laboratory supplied-geometry oracle

A second, explicitly isolated research target may use the known digital marked-B carrier and OpenCV SIFT/RANSAC to estimate one quadrilateral. The result can be supplied only to `v4-diagnose-phone -oracle-only`; it cannot be reached from `v4-extract-phone` and cannot become a production fallback.

```bash
make v4-build45-phone-oracle-diagnostic
```

or:

```bash
make v4-build45-phone-study
```

The oracle exists only to answer whether the protected data channel works when geometry is independently supplied.

### Preliminary retained-corpus result

| acquisition | matches | inliers | proposal | held-out | pilot | margin | origin | HMAC |
|---|---:|---:|---:|---:|---:|---:|---|---:|
| B/mild | 2584 | 2564 | 0.384618 | 0.333015 | 0.342214 | 0.207221 | (0,0) | PASS |
| B/angle | 3089 | 3069 | 0.320779 | 0.230254 | 0.261081 | 0.140723 | (0,0) | PASS |

Both recover `v4-b38-phone-b` on the first soft-Hamming list frame. This is **not** blind qualification. It proves that both difficult B photographs are inside the existing strength-48 protected-channel envelope when registration is correct.

The next justified production experiment must therefore remain in bounded public-evidence geometry acquisition/ranking. Build45 provides the blind matrix needed to decide which geometry hypothesis to test next.


## Qualification-host completion

The blind Build45 study was completed on the qualification host. B/mild froze 32 Build43 candidates and B/angle froze 28; exactly one candidate in each case passed held-out Build43 qualification. The production Build42 bank remained zero because a Build43 singleton is below the two-geometry production ensemble quorum; Build42 separately requires three geometries. Build46 refines this qualified-singleton state without changing either threshold. See [[Build46 Qualified Geometry Handoff|Build46-Qualified-Geometry-Handoff]].
