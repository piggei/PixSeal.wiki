# Build64 — Deep Recovery Qualified Baseline

Build64 is the first qualified production promotion after the Build45–63 phone-geometry research sequence. The complete retained nine-photo physical gate passed under Go 1.26.0, so **Build64 supersedes Build44 as the qualified smartphone physical-recovery baseline.**

## Why Build64 exists

The qualified Go 1.26.0 Build63 artifact produced the first blind authenticated recovery of retained B/mild:

- 937 fourth-pair continuation states frozen;
- 935 qualified;
- exactly **1 HMAC-authenticated**;
- authenticated state proposal `0.302815`, validation `0.240486`, oracle error `28.868 px`;
- best geometric state `22.099 px` does not authenticate;
- B/angle: 6198 continuation states, 0 qualified, 0 authenticated.

The authenticated state was therefore not oracle-selected. Geometry generation remained proposal-only and HMAC was consulted only after the complete bank was frozen and qualified.

## Qualified production ordering

Build64 leaves the Build44-qualified ordering first and unchanged:

1. Build41 direct path;
2. Build43 side-pair fallback;
3. Build42 qualified-bank/list data recovery;
4. Build40 residual warp;
5. Build64 deep recovery only if the historical path has not authenticated.

If Build41/43 cannot form the historical two-geometry ensemble, Build64 runs before returning the previous geometry rejection. This is required for B/mild, which historically exposes only one Build43 held-out-qualified candidate.

## Freeze barrier

The Build63-derived deep bank is generated using only public proposal evidence. The final fourth-pair continuation bank is frozen before:

- held-out/full-pilot qualification;
- protected-data/list decoding;
- secret-key/HMAC use.

After the bank is frozen, Build64 qualifies the entire bank with the unchanged Build41 rules, then tries deterministic single-candidate protected-data/list decoding. Only existing HMAC authentication can accept a payload.

## Qualified physical gate — PASS

```sh
make v4-build64-phone-recovery-test
make v4-build64-phone-physical-test
```

Required complete retained-corpus matrix:

| acquisition | required result |
|---|---|
| controls front/mild/angle | reject after Build64, HMAC false |
| A/front | existing Build43 path PASS; Build64 not attempted |
| A/mild | existing path PASS; Build64 not attempted |
| A/angle | existing direct PASS; Build64 not attempted |
| B/front | existing direct PASS; Build64 not attempted |
| B/mild | exact payload PASS through Build64 |
| B/angle | reject after Build64, HMAC false |

The qualification-host run produced a complete PASS and promoted Build64 over Build44 for smartphone physical recovery.

## Telemetry

When reached, `v4-extract-phone` emits a separate `build64-recovery:` line with seed count, geometry evaluations, bank size, qualified count, decode candidates/list frames and authentication status.

## Scope

Build64 changes no encoder, Format-v4 layout, pilot, strength 48, ECC/Hamming, whitening/HMAC domain, proposal score, qualification threshold or historical production quorum. The only production change is the new final deep-recovery fallback.


## Qualification-host matrix — 2026-09-24

# Qualified physical matrix

Build64 preserves every Build44-qualified path and adds the frozen Build63 deep recovery only as a final fallback after all existing phone decode paths fail.

| image | role | geometry | data | Build43 attempted | B43 frozen | B43 qualified | B43 auth | B64 attempted | B64 bank | B64 qualified | B64 auth | HMAC | payload | qualification |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| phone-control-front.jpg | control | false | false | true | 28 | 0 | false | true | 26 | 0 | false | false | - | PASS |
| phone-control-mild.jpg | control | false | true | true | 32 | 0 | false | true | 810 | 6 | false | false | - | PASS |
| phone-control-angle.jpg | control | false | false | true | 32 | 0 | false | true | 11 | 0 | false | false | - | PASS |
| phone-a-front.jpg | required-build43 | true | true | true | 32 | 8 | true | false | 0 | 0 | false | true | true | PASS |
| phone-a-mild.jpg | required-any | true | true | false | 0 | 0 | false | false | 0 | 0 | false | true | true | PASS |
| phone-a-angle.jpg | required-direct | true | true | false | 0 | 0 | false | false | 0 | 0 | false | true | true | PASS |
| phone-b-front.jpg | required-direct | true | true | false | 0 | 0 | false | false | 0 | 0 | false | true | true | PASS |
| phone-b-mild.jpg | required-build64 | true | true | true | 32 | 1 | false | true | 937 | 935 | true | true | true | PASS |
| phone-b-angle.jpg | required-reject | false | false | true | 28 | 1 | false | true | 6198 | 0 | false | false | false | PASS |

Required gate: controls reject; all Build44 required passes remain authenticated without Build64; B/mild authenticates through Build64; B/angle remains rejected.


At the Build64 checkpoint, Build64 became the qualified smartphone physical-recovery baseline. Build66 later superseded it with exact semantic equivalence plus qualified scheduling performance. Build44 remains the historical deterministic-JPEG/Go-1.26 qualification milestone and all of its authenticated paths remain unchanged inside Build64.
