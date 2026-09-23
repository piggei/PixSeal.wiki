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
Build-specific ignored diagnostics such as `v4-phone private/build48-diagnostics/`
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
