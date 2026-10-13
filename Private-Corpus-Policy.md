# Private Corpus Policy

PixSeal uses private images, scans, photographs, and generated fixtures for physical qualification. Those materials are deliberately **not distributed with source/release archives**.

## Separation from the source license

The PolyForm Noncommercial license applies to the PixSeal source distribution. It does not automatically grant rights to private qualification photographs, scans, source images, or generated physical fixtures.

## Repository hygiene

Private material is kept outside public source packages. Known private trees include categories such as:

```text
original source images
historical print-camera acquisitions
historical print-scan acquisitions
private generated fixtures
Format-v4 physical acquisitions
Format-v4 smartphone acquisitions
Build-specific ignored diagnostics such as `v4-phone private/build48-diagnostics/`, `v4-phone private/build50-diagnostics/`, `v4-phone private/build51-diagnostics/`, `v4-phone private/build52-diagnostics/`, `v4-phone private/build53-diagnostics/`, `v4-phone private/build54-diagnostics/`, `v4-phone private/build55-diagnostics/`, `v4-phone private/build56-diagnostics/`, and `v4-phone private/build57-diagnostics/`
```

The public source tree contains scripts and manifests needed to reproduce tests locally, not the acquisition bytes themselves.

## Why the separation matters

The private physical corpus serves three purposes:

1. qualification of real-world print/scan/phone behavior;
2. negative-control validation;
3. regression evidence across builds.

It is **not** a training set that the decoder may memorize.

## Derived telemetry

Build-specific private test targets may create TSV/Markdown summaries and stderr logs under ignored private diagnostics directories. These remain generated private evidence unless explicitly published separately.

## Format separation

Historical Format-v3 physical acquisitions must not be relabeled as Format-v4 evidence. A v4 physical claim requires a carrier actually generated with the v4 encoder/pilot/frame.

## Release check

Before publishing a source archive or pushing commits, verify that no private directory, acquisition file, or symlink to private material has entered the package or Git history.


## Build50 private diagnostics

Build50 reuses the retained B/mild and B/angle smartphone captures plus the marked-B digital reference only in the private lab script. Both blind top4 refinement JSON files are written before SIFT/reference registration starts. The key may be used only after a geometry is frozen and held-out-qualified for diagnostic HMAC. Build50 private JSON/TSV/Markdown/oracle outputs are never shipped.


## Build51 private diagnostics

Build51 reuses only the retained B/mild and B/angle smartphone captures plus the marked-B digital reference. Both blind local-surface JSON files are written before SIFT/reference registration starts. The key is used only after geometry freeze for diagnostic HMAC on final held-out-qualified states. Trace, stencil, oracle, TSV and Markdown outputs under `v4-phone private/build51-diagnostics/` remain private and are never shipped.


## Build52 private diagnostics

Build52 reuses only the retained B/mild and B/angle captures plus the marked-B digital reference. Both blind restart JSON files are complete before SIFT/reference registration starts. The geometry bank contains the unchanged coarse endpoint plus proposal-only `2 -> 1 px` restart intermediate states; it is frozen before held-out/full-pilot qualification. The key is used only after qualification for diagnostic HMAC, and oracle error is post-hoc. All Build52 JSON/TSV/Markdown output under `v4-phone private/build52-diagnostics/` remains private and is never shipped.


## Build53 private diagnostics

Build53 reuses only the retained B/mild and B/angle captures plus the marked-B digital reference. Both blind pair-escape JSON files are complete before SIFT/reference registration starts. Root creation, 1 px coordinate-local classification and pair generation/ranking use proposal evidence only; the complete bank is frozen before held-out/full-pilot qualification. The key is used only after qualification for diagnostic HMAC, and oracle error is post-hoc. All Build53 JSON/TSV/Markdown output under `v4-phone private/build53-diagnostics/` remains private and is never shipped.


## Build54 private diagnostics

Build54 reuses only the retained B/mild and B/angle captures plus the marked-B digital reference. Both blind continuation JSON files are complete before SIFT/reference registration starts. Root/pair generation and every 1 px continuation move use proposal evidence only; all accepted intermediates are frozen before held-out/full-pilot qualification. The key is used only after qualification for diagnostic HMAC, and oracle error is post-hoc. All Build54 JSON/TSV/Markdown output under `v4-phone private/build54-diagnostics/` remains private and is never shipped.

## Build55 private diagnostics

Build55 reproduces the Build54 blind continuation bank and evaluates all 16 +/-1 px siblings independently from each frozen continuation parent. Sibling retention is proposal-only. Both blind sibling-stencil JSON files are complete before SIFT/reference registration starts; held-out/full-pilot qualification and diagnostic HMAC are downstream of the frozen sibling bank. All Build55 JSON/TSV/Markdown output under `v4-phone private/build55-diagnostics/` remains private and is never shipped.


## Build56 private diagnostics

Build56 reproduces the complete Build55 blind sibling bank. Every frozen sibling is first classified with the complete independent +/-1 px single-coordinate stencil using proposal only; only proposal-local siblings receive the bounded 112-combination coupled pair scan, with at most eight pair states retained by proposal. Both blind Build56 JSON files are complete before SIFT/reference registration starts. Held-out/full-pilot qualification and diagnostic HMAC are downstream of the frozen second-pair bank. All Build56 JSON/TSV/Markdown output under `v4-phone private/build56-diagnostics/` remains private and is never shipped.

## Build57 private diagnostics

Build57 reproduces the complete Build56 blind bank and continues every retained second-pair state with bounded proposal-only 1 px coordinate descent, retaining every accepted intermediate. Both blind Build57 JSON files are complete before SIFT/reference registration starts. Held-out/full-pilot qualification and diagnostic HMAC are downstream of the frozen second-pair continuation bank. All Build57 JSON/TSV/Markdown output under `v4-phone private/build57-diagnostics/` remains private and is never shipped.



## Build58 private diagnostics

Build58 outputs under `v4-phone private/build58-diagnostics/` remain private. Both blind second-pair sibling-stencil JSON files must be complete before SIFT/reference registration starts. Qualification/HMAC are downstream of the frozen sibling bank. These JSON/TSV/Markdown diagnostics are never shipped in source archives.


Build59 private outputs belong under `v4-phone private/build59-diagnostics/` and must never be packaged with public source releases.

Build60 private outputs belong under `v4-phone private/build60-diagnostics/` and must never be packaged with public source releases.

Build61 private outputs belong under `v4-phone private/build61-diagnostics/` and must never be packaged with public source releases.

Build62 private outputs belong under `v4-phone private/build62-diagnostics/` and must never be packaged with public source releases.

## Build64 private qualified matrix

Build64 reuses the complete retained Build38 nine-photo corpus. Qualification-gate logs and `build64-phone-matrix.tsv/.md` belong under `v4-phone private/build64-diagnostics/` and must not be included in source or release archives. The gate passed and promoted Build64 to the qualified smartphone baseline.


## Build65 private equivalence/performance output

Build65 reuses the retained Build38 nine-photo corpus. Its logs and matrix live under `v4-phone private/build65-diagnostics/` and remain private. The matrix includes exact Build64 semantic telemetry checks plus per-image elapsed milliseconds; no acquisition or matrix output is shipped with source archives.


## Build66 private equivalence/performance output

Build66 reuses the same retained Build38 nine-photo corpus and writes logs/matrix only under `v4-phone private/build66-diagnostics/`. Correctness requires exact Build64 semantic telemetry. The qualified same-host artifact records Build65 milliseconds and per-image speedup; B/mild improved 1.522x and the full matrix 8.3%. These private timing/telemetry artifacts and all acquisition images remain excluded from source archives.

## Build67 private profiling output

Build67 reuses the same retained Build38 nine-photo corpus and writes only under `v4-phone private/build67-diagnostics/`. The profile contains exact semantic-equivalence checks plus stage timings and physical-work counters. These logs/matrices remain private and are not shipped in source or release archives. Build67 does not change the qualified baseline.


## Build68 private equivalence/performance output

Build68 reuses the same retained Build38 nine-photo corpus and writes only under `v4-phone private/build68-diagnostics/`. The report must preserve exact Build64/65/66 semantic counters and outcomes while recording Build68 stage timing, whole-command comparison against Build66, and qualification/deep comparison against the returned Build67 profile when available. These logs/matrices remain private and are never shipped in source or release archives. Two independent Build68 gates passed and Build68 is now the qualified baseline; the retained diagnostics remain reproducibility evidence.

## Build90/91 private qualification evidence

Build90 full physical diagnostics remain under `v4-phone private/build90-diagnostics/`; Build91 paired AB/BA diagnostics remain under `v4-phone private/build91-paired-profile/`. The acquisition JPEGs, secret key, payload files, stderr logs and raw private diagnostic directories are never packaged.

The source tree may retain non-sensitive numeric qualification summaries under `docs/qualified-baselines/`, including the Build90 promotion summary and exact Build91 paired rows. Those source-controlled summaries contain no private image bytes or secret material and are used only as reproducibility/performance references for later candidates.
