# Testing and Qualification

PixSeal distinguishes **release baseline**, **qualification corpus**, and **research suites**. Some historical research targets deliberately map known v3 limits and can remain red without invalidating the qualified release baseline.

## Build43 qualification status

The Build43 private smartphone physical gate has been reproduced with the qualified **Go 1.25.1** toolchain:

```text
controls=3/3
A/front=1/1
A/mild=1/1
A/angle=1/1
B/front=1/1
Build43 physical gate: PASS
```

`A/front` is the new Build43 recovery. `A/mild` remains the Build42 qualified-bank/list-decoder recovery; `A/angle` and `B/front` remain direct Build41 passes. B/mild/B-angle are informational rejects.

The final complete Build43 qualification run was executed on 2026-09-23 from the final source package with **Go 1.25.1** selected by the repository and ImageMagick 7.1.2-18 available. The report executed **62 targets** and completed with:

```text
Release baseline: PASS
Qualification corpus: PASS
Research suites: ATTENTION (4 experimental targets failed)
Overall: FAIL (4 targets failed)
```

The four remaining red targets are research-only diagnostics (`geometry-test`, `affine-test`, `composition-test`, and `lattice-test`). `perspective-test` passes. The release/qualification status is therefore green even though the aggregate research run retains `Overall: FAIL` to keep experimental limits visible.

## Qualified toolchain gate

All repository Makefile Go commands select **Go 1.25.1**. `make build` always rebuilds `dist/pixseal`, preventing a stale Go 1.26 binary from being silently reused. `make all-test` records both the host Go version and the selected qualified Go version in the report.

```sh
make toolchain-check
make v4-build43-phone-physical-test
make all-test ALL_TEST_REPORT=report_build_43.txt
```

Go 1.26+ is not qualified for Build43 JPEG physical recovery; see [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).

## Key Build43 gates

```text
toolchain-check                           Go 1.25.1
version-check                              PASS
vet                                        PASS
release-unit                               PASS
v3-freeze-check                            PASS
v4-pilot-lock-check                        PASS
v4-build37-scanner-registration-test       PASS
v4-build41-phone-basin-test                PASS
v4-build42-phone-data-test                 PASS
v4-build43-phone-side-pair-test            PASS
v4-build43-phone-physical-test              PASS
core-target-check                          PASS
```

## Historical research reds

### `geometry-test`

The older v3 research geometry suite still exposes image/profile-dependent boundaries, especially on LQ and composed transformations.

### `affine-test`

The final Build43 report keeps this research target red; its failures remain outside the release and qualification gates.

### `composition-test`

The final Build43 report keeps this research target red; it remains a non-gating diagnostic of composed-transform limits.

### `lattice-test`

The final Build43 report keeps this research target red; it remains a non-gating diagnostic of direct-lattice limits.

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

All four reusable-core targets remain part of the Build43 qualification harness; compilation uses Go 1.25.1.
