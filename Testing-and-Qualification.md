# Testing and Qualification

PixSeal distinguishes **release baseline**, **qualification corpus**, and **research suites**. This distinction matters because some research targets intentionally map known limitations and may remain red without invalidating the qualified release baseline.

## Build41 all-test result

The complete Build41 `make all-test` run executed **59 targets**.

```text
Release baseline:      PASS
Qualification corpus:  PASS
Research suites:       ATTENTION (4 experimental targets failed)
Overall:               FAIL (4 targets failed)
```

The four red targets are historical research suites:

```text
geometry-test
affine-test
composition-test
lattice-test
```

They are not Build41 regressions. The current Format-v4 progression through Build41 remains green.

## Key Build41 qualification gates

```text
version-check                              PASS
vet                                        PASS
release-unit                               PASS
v3-freeze-check                            PASS
v4-pilot-lock-check                        PASS
corpus-manifest-check                      PASS
v4-build34-projective-frame-corpus-test    PASS
v4-build35-projective-api-test             PASS
v4-build36-soft-channel-test               PASS
v4-build37-scanner-registration-test       PASS
v4-build38-phone-channel-test              PASS
v4-build39-phone-registration-test         PASS
v4-build40-phone-residual-test             PASS
v4-build41-phone-basin-test                PASS
v4-frame-test                              PASS
v4-frame-corpus-test                       PASS
perspective-test                           PASS
core-target-check                          PASS
```

## Baseline robustness

The Build41 report records `deep-test` as:

```text
66 passed
0 failed
0 timeouts
33 skipped
```

The ~200 MP HQ source is intentionally skipped by bounded tests whose configured image budget is lower. A SKIP is not counted as a PASS.

`extreme-test` also passes as a target. Its internal failures are expected because it deliberately maps the point at which transformations become unrecoverable.

## Historical research reds

### `geometry-test`

The older v3 research geometry suite still exposes image/profile-dependent boundaries, especially on LQ and composed transformations.

### `affine-test`

The current report has only two failures, both LQ `sheary8`; corresponding MQ cases pass.

### `composition-test`

The LQ composed anisotropic-scale + rotation case fails while the corresponding MQ case passes.

### `lattice-test`

Three LQ cases fail while all four MQ cases pass.

These targets remain useful diagnostics. They should not be “fixed” indiscriminately while Format-v4 physical work remains the active research objective.

## Physical success criteria

For all physical paths, **only a valid HMAC-authenticated payload counts as recovery**. Geometry scores, pilot detection, ECC statistics, CRC results, and diagnostics are evidence, not success.

Negative controls are mandatory. A geometry algorithm that recovers marked images but also qualifies unmarked controls is not acceptable.

## Portability gate

The reusable core is checked for:

```text
linux/amd64
windows/amd64
android/arm64
ios/arm64
```

All four pass in the Build41 qualification report.
