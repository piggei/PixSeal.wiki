# Build64 — Deep Recovery Production Candidate

Build64 is the first production-candidate promotion after the Build45–63 phone-geometry research sequence. **Build44 remains the latest qualified production milestone until the complete Build64 physical gate passes.**

## Why Build64 exists

The qualified Go 1.26.0 Build63 artifact produced the first blind authenticated recovery of retained B/mild:

- 937 fourth-pair continuation states frozen;
- 935 qualified;
- exactly **1 HMAC-authenticated**;
- authenticated state proposal `0.302815`, validation `0.240486`, oracle error `28.868 px`;
- best geometric state `22.099 px` does not authenticate;
- B/angle: 6198 continuation states, 0 qualified, 0 authenticated.

The authenticated state was therefore not oracle-selected. Geometry generation remained proposal-only and HMAC was consulted only after the complete bank was frozen and qualified.

## Candidate ordering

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

## Physical candidate gate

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

Only a complete PASS can promote Build64 over Build44.

## Telemetry

When reached, `v4-extract-phone` emits a separate `build64-recovery:` line with seed count, geometry evaluations, bank size, qualified count, decode candidates/list frames and authentication status.

## Scope

Build64 changes no encoder, Format-v4 layout, pilot, strength 48, ECC/Hamming, whitening/HMAC domain, proposal score, qualification threshold or historical production quorum. The only candidate change is the new final deep-recovery fallback.
