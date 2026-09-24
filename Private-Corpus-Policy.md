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
Build-specific ignored diagnostics such as `v4-phone private/build48-diagnostics/`, `v4-phone private/build50-diagnostics/`, `v4-phone private/build51-diagnostics/`, `v4-phone private/build52-diagnostics/`, and `v4-phone private/build53-diagnostics/`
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
