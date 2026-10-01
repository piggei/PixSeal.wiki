# Build68 — qualification pixel-plane reuse

Build68 is a **historical qualified smartphone baseline**, selected directly from the completed Build67 retained-corpus profile. It preserves Build66/Build64 semantics exactly while reusing the already-built post-freeze `pixelPlane` during full-pilot qualification.

## Why this experiment exists

Build67 passed semantic equivalence on all nine retained smartphone cases and reproduced the qualified B/mild logical telemetry exactly:

```text
geometry evaluations:      79259
bank:                      937
qualified:                 935
logical decode candidates: 691
logical list frames:       2120047
HMAC/payload:              PASS
```

Its B/mild deep profile was:

| stage | time |
|---|---:|
| geometry | 288049 ms |
| one post-freeze plane preparation | 272 ms |
| qualification | 307583 ms |
| ordered decode wall | 35828 ms |
| total deep fallback | 631733 ms |

Only 5 candidates were physically speculative beyond the logical first-HMAC prefix. Summed list/Hamming/HMAC worker time was only 7061 ms.

The dominant B/mild cost is therefore serial qualification, not list enumeration or Build66 speculative batching.

## Concrete implementation redundancy

The historical qualifier already owns a reusable `pixelPlane` for held-out validation, but its full-pilot gate calls the image-based detector:

```text
experimentalV4PhoneBuild41Qualify(...)
        ↓
experimentalV4DetectPilotProjective(img, ...)
        ↓
newPixelPlane(img)
```

That means the same raster is rebuilt for each candidate reaching full-pilot qualification.

Build68 adds a separate detector that consumes the already-built plane:

```text
experimentalV4DetectPilotProjectivePlane(...)
```

The old detector is left available and unchanged so exact equivalence can be tested directly.

## Frozen semantics

Build68 changes none of these:

- Format-v4 encoder/wire format;
- locked public pilot;
- strength 48;
- Build64 deep-search bounds, proposal score or bank content;
- Build65 seed-parallel scheduling;
- bank freeze/order;
- held-out validation arithmetic;
- proposal/validation/pilot thresholds;
- full-pilot residue/origin/score arithmetic;
- Build66 decode worker count or candidate-stable batch boundaries;
- profile order;
- protected-data sampling;
- Hamming/list enumeration;
- whitening/HMAC domains;
- first logical HMAC winner;
- fallback order;
- Build64 logical telemetry.

## Build68 path

```text
Build65 seed-parallel blind bank
        ↓
complete Build64-order bank freeze
        ↓
one post-freeze pixelPlane
        ↓
serial full qualification using the same plane
        ↓
Build66 candidate-stable parallel decode batches
        ↓
strict Build64-order consumption
        ↓
first logical HMAC success
```

## Exact regressions

The Build68 regression suite compares the plane-consuming detector against the historical image-consuming detector on the same raster/projective mappings. The entire detection structure must compare exactly, including floating-point score and margin.

The Build68 qualifier is also compared directly with the historical Build41 qualifier and must return identical validation, full-pilot detection, evaluation count and qualification decision.

## Two-run qualification evidence

Both Go 1.26.0 runs preserved:

```text
controls       reject
A/front        pass historical Build43 path
A/mild         pass historical path
A/angle        pass direct
B/front        pass direct
B/mild         79259 evals / 937 bank / 935 qualified / 691 logical candidates / 2120047 logical frames / HMAC+payload PASS
B/angle        6198 bank / 0 qualified / reject
```

For B/mild, physical decode stayed `696` candidates with exactly `5` speculative candidates in both runs. Qualification fell from Build67 `307583 ms` to `58374 ms` and `64253 ms`, a `61313.5 ms` mean (~5.02x faster / -80.1%). Whole-command B/mild elapsed was `317089 ms` and `362286 ms` versus Build66 `544038 ms`; the complete matrix was `1827596 ms` and `1902847 ms` versus Build66 `2175687 ms`. Geometry varied between runs and is not attributed to plane reuse.

## Commands

```bash
make v4-build68-phone-plane-reuse-test
make v4-build68-phone-physical-test
```

The physical gate writes:

```text
v4-phone private/build68-diagnostics/build68-phone-plane-reuse.tsv
v4-phone private/build68-diagnostics/build68-phone-plane-reuse.md
```

The report compares whole-command elapsed time with Build66 and, when the Build67 profile is available, compares Build68 deep and qualification time directly with Build67.

## Qualified result and promotion

Correctness was mandatory before performance interpretation. Two independent Go 1.26.0 retained-corpus runs passed the entire nine-photo semantic matrix with every Build64 logical counter unchanged. B/mild qualification was 58,374 / 64,253 ms versus Build67 307,583 ms; mean B/mild elapsed was 339,687.5 ms versus Build66 544,038 ms; mean complete-matrix elapsed was 1,865,221.5 ms versus Build66 2,175,687 ms. Build68 was therefore promoted as the qualified smartphone baseline at that checkpoint; it was later superseded by Build71 and Build73.
