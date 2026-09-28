## Build71 ordered generation-four parallel gate

Build71 is a performance candidate, **not yet a new qualified baseline**. Build68 remains qualified.

```bash
make clean
make v4-build71-phone-gen4-parallel-test
make v4-build71-phone-physical-test
```

The physical gate must preserve all nine outcomes plus the exact Build64 geometry-evaluation, bank, qualification, logical decode-candidate and logical list-frame counts. It writes `v4-phone private/build71-diagnostics/build71-phone-gen4-parallel.tsv` and `.md`, reporting current wall/geometry time against the retained Build68 baseline. Timing cannot override a semantic mismatch.

## Build70 dominant-seed genealogy gate

Build70 is **not** a new qualified baseline. Its completed retained gate preserved Build68 exactly while profiling the dominant seed genealogy selected by Build69.

```bash
make clean
make v4-build70-phone-seed-genealogy-test
make v4-build70-phone-physical-test
```

The physical gate must preserve all nine outcomes and the exact Build64/66/68 logical counters. It writes `v4-phone private/build70-diagnostics/build70-phone-seed-genealogy.tsv` and `.md`.

## Build69 geometry profiling gate — PASS

The qualified Go 1.26.0 retained gate passed semantic equivalence on all nine cases. Max-seed time accounted for 96.2–99.7% of seed-parallel wall time in all deep-recovery cases, selecting Build70 for finer genealogy profiling. Build68 remains the baseline.

## Build64 qualified physical gate — PASS

```sh
make v4-build64-phone-recovery-test
make v4-build64-phone-physical-test
```

The complete retained nine-photo matrix passes under Go 1.26.0. Controls front/mild/angle exercise the fallback and reject; A/front, A/mild, A/angle and B/front authenticate through their existing historical paths without reaching Build64; B/mild authenticates exact `v4-b38-phone-b` through Build64; B/angle exercises Build64 and remains rejected. Build64 superseded Build44 at that checkpoint; Build66 later superseded Build64 after exact semantic equivalence plus same-host performance qualification.

```text
controls 3/3 reject
A/front PASS (historical Build43 path; Build64 not attempted)
A/mild PASS (historical path; Build64 not attempted)
A/angle PASS (direct; Build64 not attempted)
B/front PASS (direct; Build64 not attempted)
B/mild PASS (Build64 deep recovery; bank 937 / qualified 935 / authenticated true)
B/angle REJECT (Build64 bank 6198 / qualified 0 / authenticated false)
Build64 qualified physical gate: PASS
```

## Build63 private research gate

```sh
make v4-build63-phone-fourth-pair-continuation-test
make v4-build63-phone-fourth-pair-continuation-diagnostic
```

Build63 is not a production qualification. The diagnostic freezes both complete fourth-pair banks before qualification/HMAC and creates SIFT/reference oracle data only afterwards. The summary reports whole-bank fourth-pair qualification/HMAC counts because Build60 previously demonstrated rare non-target B/angle qualification leakage under expanded banks.

## Build59 completed research gate

Build59 closed as `third-pair-qualified-gain` on the Go 1.26.0 host: B/mild 180 third-pair states / 175 qualified / 0 HMAC, best qualified target geometry 25.407 px; B/angle target not triggered and its full third-pair bank has 0 qualified states.

# Testing and Qualification

## Build44 historical qualification status

Build44 closes the JPEG/toolchain reproducibility issue found during Build43. The repository now selects **Go 1.26.0** and routes JPEG input through PixSeal's deterministic `internal/jpeglegacy` decoder.

Public deterministic-ingest qualification:

```text
make v4-build44-go126-jpeg-compat-test
TestDeterministicLegacyJPEGFixture               PASS
TestOpenImageUsesDeterministicLegacyJPEGDecoder PASS
```

Private strength-48 smartphone physical qualification on Go 1.26.0:

```text
controls=3/3
A/front=1/1
A/mild=1/1
A/angle=1/1
B/front=1/1
Build44 Go 1.26 physical gate: PASS
```

`B/mild` and `B/angle` remain informational rejects. No geometry, Format-v4, ECC/HMAC or strength changes were required to obtain this qualification.

The preferred commands are now:

```sh
make toolchain-check
make v4-build44-jpeg-compat-test
make v4-build44-phone-physical-test
make all-test ALL_TEST_REPORT=report_build_44.txt
```

`make build` always rebuilds `dist/pixseal` with Go 1.26.0. The historical `v4-build44-go126-*` names remain available as explicit qualification regressions.

## Build43 historical qualification

Build43 was qualified with Go 1.25.1 because the Go 1.26 standard-library JPEG decoder changed the canonical physical raster. Its final 62-target report recorded release baseline PASS and qualification corpus PASS, with four historical research-only reds. Build44 preserves that watermark behavior while removing the toolchain JPEG dependency.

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

All four reusable-core targets remain part of the Build44 qualification harness; compilation uses the qualified Go 1.26.0 toolchain. Go 1.25.1 remains only the historical Build43 reference.


## Build45 diagnostic targets

Build45 does not add a new physical qualification gate. At this research checkpoint, Build44 was the latest qualified milestone. The following targets are research-only:

```bash
make v4-build45-phone-diagnostic
make v4-build45-phone-oracle-diagnostic
make v4-build45-phone-study
```

The first uses only the unchanged production path. The second requires Python OpenCV/SIFT and a private digital marked-B reference; it is explicitly non-production.


## Build46 diagnostic target

Build46 adds no release/physical qualification gate. At this research checkpoint, Build44 was the latest qualified milestone. The source regression is:

```bash
make v4-build46-phone-handoff-test
```

The private research target is:

```bash
make v4-build46-phone-handoff-diagnostic
```

It completes blind Build41/43 diagnostics before any SIFT/reference geometry is generated. Optional oracle distances are post-hoc only. No production quorum is changed.


## Build47 diagnostic target

Build47 adds no release gate. At this research checkpoint, Build44 was the latest qualified milestone. Run `make v4-build47-phone-frozen-bank-test` for the source regression and `make v4-build47-phone-frozen-bank-diagnostic` for the private three-tier study: production, selected-pair depth, then all-pair extension. On the qualification host, B/mild remains 59.734 px oracle-nearest through selected-pair depth, then improves to 34.049 px only in the all-pair tier (`top+left`, pair rank 3, cell rank 0); that nearest candidate is not qualified. B/angle remains thousands of pixels from the oracle.

## Build48 diagnostic target

Build48 adds no release gate. At this research checkpoint, Build44 was the latest qualified milestone. Run `make v4-build48-phone-local-refine-test` for the source regression and `make v4-build48-phone-local-refine-diagnostic` for the private B/mild/B/angle study. Seed selection and local geometry refinement use proposal evidence only; all refined geometries are frozen before held-out qualification. The reference-assisted oracle is computed only after both blind JSON outputs exist.


## Build49 diagnostic target

Build49 adds no release gate. At this research checkpoint, Build44 was the latest qualified milestone. Run `make v4-build49-phone-proposal-ranking-test` for source regressions and `make v4-build49-phone-proposal-ranking-diagnostic` for the private rank/seed-depth/correlation study. The blind Build49 CLI accepts no key and both blind JSON files are fixed before SIFT/reference geometry is created.


## Build50 diagnostic target

Build50 adds no release or qualification gate. At this research checkpoint, Build44 was the latest qualified milestone. Run `make v4-build50-phone-top4-refine-test` for source regressions and `make v4-build50-phone-top4-refine-diagnostic` for the private nested top2/top4 refinement study. Blind selection/refinement uses proposal evidence only; all refined geometries are frozen before held-out qualification, diagnostic HMAC is post-qualification only, and SIFT/reference geometry is created only after both blind outputs exist.


## Build51 completed diagnostic

Build51 adds no release or qualification gate. The qualification-host run classifies B/mild `optimizer-opportunity`: the target seed is 34.049 px, the ordinary refinement ends at 43.168 px, and stencil point `corner-2-x +2` improves proposal by +0.006966 while post-hoc oracle error improves by 1.607 px to 32.442 px. B/angle has no better-both point and remains `proposal-surface-misaligned`. At this research checkpoint, Build44 was the latest qualified milestone.

## Build52 completed diagnostic

Both Build52 targets pass on the qualified Go 1.26.0 host. B/mild is `optimizer-partial-gain` (31.747 px best retained; 32.442 px best qualified; no HMAC) and B/angle is `optimizer-no-gain`. Build52 remains research-only and does not change the Build44 qualification gate.

## Build53 diagnostic target

Run `make v4-build53-phone-pair-escape-test` for source regressions and `make v4-build53-phone-pair-escape-diagnostic` for the private B/mild/B/angle coupled pair-escape study. Root generation, 1 px locality testing and coupled pair generation/ranking are proposal-only. The complete root/pair geometry bank is frozen before held-out/full-pilot qualification; diagnostic HMAC is post-qualification only, and SIFT/reference geometry is created only after both blind pair-escape JSON files exist. Build53 is research-only and does not change the Build44 qualification gate.


## Build54 research gates

Build54 does not alter the Build44 production qualification matrix. Its research-only host commands are:

```bash
make v4-build54-phone-pair-continuation-test
make v4-build54-phone-pair-continuation-diagnostic
```

The diagnostic freezes both blind continuation banks before SIFT/reference oracle generation. The qualified host result is `continuation-qualified-gain` on B/mild (best qualified retained state 30.539 px, no HMAC) and `continuation-not-triggered` on B/angle. No Build54 result is promoted to production.

## Build55 research gates

Build55 does not alter the Build44 production qualification matrix. Its research-only host commands are:

```bash
make v4-build55-phone-sibling-stencil-test
make v4-build55-phone-sibling-stencil-diagnostic
```

The diagnostic evaluates all 16 independent +/-1 px siblings from each frozen Build54 continuation parent using proposal only, freezes both blind sibling banks, and only then performs held-out/full-pilot qualification, diagnostic HMAC and post-hoc SIFT/reference reporting. Any HMAC success would still require a separate production candidate and a full unchanged Build44 physical qualification before promotion.


## Build55 qualified research result

The Go 1.26.0 Build55 host diagnostic closes B/mild as `sibling-qualified-gain`: target candidate 10 retains 91 proposal-improving siblings, the best qualified sibling improves post-hoc oracle error `30.539 -> 29.778 px` while proposal improves `0.257772 -> 0.266832`, and HMAC remains false. B/angle remains `sibling-not-triggered`. Complete-bank counts are 93 frozen / 76 qualified / 0 authenticated siblings on B/mild and 106 / 0 / 0 on B/angle. At this research checkpoint, Build44 was the production qualification baseline.

## Build56 qualified research result

The qualification-host Build56 diagnostic closes B/mild as `sibling-pair-qualified-gain`: target candidate 10 retains 65 second-pair states and the best qualified state improves post-hoc oracle error `29.778 -> 28.514 px` while proposal rises `0.266832 -> 0.273793`; HMAC remains false. Complete-bank counts are 68 / 51 / 0 frozen-qualified-authenticated second-pair states on B/mild and 176 / 0 / 0 on B/angle. The B/angle target remains `sibling-pair-not-triggered`. At this research checkpoint, Build44 was the production qualification baseline.

## Build57 research gate

Build57 is not a production qualification. On the qualified Go 1.26.0 host run:

```bash
make v4-build57-phone-sibling-pair-continuation-test
make v4-build57-phone-sibling-pair-continuation-diagnostic
```

The blind procedure must freeze both B/mild and B/angle second-pair continuation banks before SIFT/reference oracle generation. Continuation generation, acceptance and stopping are proposal-only. Only an HMAC-authenticated blind result can motivate a later, separate production candidate, which must then re-pass the complete Build44 physical matrix.


## Build58 research gate

Build58 is not a production qualification. On the qualified Go 1.26.0 host, run:

```bash
make v4-build58-phone-second-pair-sibling-stencil-test
make v4-build58-phone-second-pair-sibling-stencil-diagnostic
```

The diagnostic must freeze both blind sibling banks before reference/SIFT registration. A research `PASS` or a `second-pair-sibling-qualified-gain` label does not modify production behavior; only HMAC-authenticated blind recovery can motivate a separately gated production candidate.


## Build65 deterministic seed-parallel equivalence gate — PASS

The qualified Go 1.26.0 Build65 host run passes the complete retained nine-photo matrix and reproduces exact Build64 deep-recovery seed/evaluation/bank/qualification/decode/list-frame counts on every fallback case. `build65-parallel` reports eight seed workers on the measured host. Build65 is not promoted because Build64 lacks matched per-image timing and B/mild remains expensive at 828036 ms.

## Build66 ordered parallel decode equivalence/performance gate

`make v4-build66-phone-physical-test` requires the same exact Build64 semantic counters and outcomes, plus `build65-parallel` and `build66-decode-parallel` scheduling telemetry on fallback cases. Qualification remains serial and unchanged. The Build66 decode results are consumed in original candidate order, preserving the first logical HMAC success. When the retained Build65 matrix is present, the report also records Build65 baseline milliseconds and per-image `speedup_vs_build65`. Timing remains separate from correctness. The same-host result passed exact equivalence and showed a useful gain, so Build66 became the qualified baseline at that checkpoint; Build68 later superseded it.


### Build66 qualified host result — 2026-09-25

The complete nine-photo gate passed with exact Build64/65 semantic telemetry and outcomes. Same-host B/mild improved 828036 -> 544038 ms (1.522x), and total matrix time improved 2372255 -> 2175687 ms (-8.3%). Build66 was promoted as the qualified smartphone baseline at that checkpoint and was later superseded by Build68.

## Build67 deep-recovery profiling gate

Build67 is a research/observability gate, not a new qualification baseline. Run:

```bash
make v4-build67-phone-profile-test
make v4-build67-phone-physical-test
```

The physical gate must reproduce every Build64/65/66 outcome and logical counter exactly, while adding `build67-profile` stage timing and physical-work telemetry. It writes `build67-phone-profile.tsv/.md` under `v4-phone private/build67-diagnostics/`. Any Build66 timing comparison is informational; Build67 remains non-promoted and is used only to select the first Build68 implementation optimization.

The retained Build67 host run has now completed with semantic PASS. On B/mild it reported 288049 ms geometry, 307583 ms qualification and 35828 ms ordered decode wall, selecting qualification pixel-plane reuse as the Build68 target.

## Build68 qualification plane-reuse gate

Run on the qualified Go 1.26.0 host:

```bash
make v4-build68-phone-plane-reuse-test
make v4-build68-phone-physical-test
```

The physical gate preserves the complete Build64/65/66 semantic matrix and logical counters exactly. It writes `build68-phone-plane-reuse.tsv/.md` under `v4-phone private/build68-diagnostics/`, compares whole-command time against Build66, and when available compares deep/qualification timing against the returned Build67 profile. Two independent Go 1.26.0 runs passed: B/mild remained `937/935/691/2120047` with HMAC/payload PASS, B/angle remained `6198/0` reject, and B/mild qualification fell to 58,374 / 64,253 ms from Build67 307,583 ms. Build68 is now the qualified smartphone baseline.

