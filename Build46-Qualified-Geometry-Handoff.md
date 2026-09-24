# Build46 Qualified Geometry Handoff

Build55 was the active research snapshot at that checkpoint. At this research checkpoint, Build44 was the latest qualified smartphone milestone.

Build46 changes no production decoder rule. It studies the exact state exposed by the Build45 qualification-host run: both remaining marked-B failures freeze many Build43 candidates, but only one candidate per image survives held-out qualification.

| image | Build43 frozen | Build43 qualified | production Build42 bank | HMAC |
|---|---:|---:|---:|---:|
| B/mild | 32 | 1 | 0 | false |
| B/angle | 28 | 1 | 0 | false |

The empty Build42 bank is not by itself a handoff bug. The production Build43 phone path requires **two** qualified geometries before accepting its direct ensemble. Build42 independently requires **three** already-qualified geometries for its three-member list bank. A singleton therefore stops before either production path by design.

## Build46 question

Build46 asks whether that single held-out-qualified geometry is already data-viable.

After blind Build41/43 search has completed and the candidate is frozen and qualified, the research command may decode that candidate alone with the unchanged Build42 soft-Hamming list. HMAC is observed only as the final diagnostic result and cannot feed back into geometry.

The important classifications are:

- `qualified-ensemble-shortfall`: the singleton authenticates diagnostically but production correctly lacks the required two-geometry ensemble;
- `qualified-candidate-mismatch`: the singleton passes held-out pilot qualification but does not authenticate even when decoded alone;
- `build42-bank-shortfall`: at least two geometries qualify but fewer than the three required by Build42;
- `qualified-handoff-available`: at least three geometries qualify.

## Oracle comparison

If the marked-B reference and Python OpenCV/SIFT are available, the private script generates a reference quadrilateral **only after both blind diagnostics have completed**. Candidate-to-oracle corner distance is then calculated post-hoc from the already-written JSON.

The oracle cannot create, refine, rank or qualify blind geometry and is never available to `v4-extract-phone`.

## Commands

Source regression:

```bash
make v4-build46-phone-handoff-test
```

Private study:

```bash
make v4-build46-phone-handoff-diagnostic
```

Results are written under:

```text
v4-phone private/build46-diagnostics/
```

Build44 deterministic JPEG ingest, Go 1.26.0 qualification, Format-v4, strength 48, the locked public pilot, Build42, ECC/Hamming, whitening/HMAC, Build37 scanner recovery and all production geometry thresholds remain frozen.
