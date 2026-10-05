# Architecture

PixSeal separates the **hidden-data format**, **geometric recovery**, **error correction**, and **authentication** layers so that each can be tested independently.

## Current smartphone optimization boundary

Build76 is the qualified smartphone baseline. Build80 is a candidate micro-optimization strictly inside continuation4 FoldScore projective block sampling: it may cache exact public image luminance values within one mapped block, but it cannot change geometry generation, ranking, ordering, qualification or protected-data processing.

## High-level pipeline

```text
source image
   ↓
frame construction
   ↓
whitening + Hamming protection
   ↓
DCT embedding
   ↓
image transformations / physical channel
   ↓
geometry recovery
   ↓
DCT margin sampling
   ↓
ECC / frame decoding
   ↓
HMAC authentication
```

## Carrier mechanism

PixSeal works on luminance DCT blocks of 8×8 pixels. Each embedded bit is represented by the relative magnitude of two DCT coefficients. The embedding strength controls the minimum separation forced between them.

For Format v3 the logical tile contains **35×32 = 1120 DCT positions** and repeats spatially across the carrier.

## Authentication model

A payload is successful only if its authenticated frame verifies. CRC32 is an error-detection aid; HMAC is the authentication mechanism.

Whitening is deterministic and key-derived, but **is not encryption**.

## Geometry and authentication are deliberately separated

Especially in Format v4, PixSeal enforces this invariant:

```text
PUBLIC PILOT / STRUCTURE
    may determine geometry

SECRET KEY / PAYLOAD / ECC / HMAC
    must not determine geometry

HMAC
    final authentication only
```

This prevents the decoder from searching arbitrary geometries until one happens to produce a plausible protected frame.

## Stable versus experimental paths

### Format v3

Format v3 is the frozen interoperability baseline. Its on-image format and production decoder are maintained for compatibility and regression safety.

### Format v4

Format v4 is an experimental branch created specifically because physical registration required an absolute public geometric observable that Format v3 did not provide strongly enough.

The v4 branch has progressed from pilot design to authenticated framing, projective recovery, scanner recovery, smartphone channel strengthening, residual correction, Build41 blind smartphone basin recovery, Build42 post-geometry list decoding, Build43 side-pair geometry fallback, and Build44 deterministic JPEG ingest.

## Portability boundary

The steganography/watermarking engine is kept in a reusable Go package. CLI tools are one frontend; future desktop/mobile graphical interfaces are intended to share the same qualified core.

See [Portability and Future GUI](Portability-and-Future-GUI).


## Qualified image-ingest boundary

Build44 makes JPEG ingest part of the PixSeal implementation contract through `internal/jpeglegacy`. The reusable core remains pure Go and the project is physically qualified with Go 1.26.0 while preserving cross-compilation targets.


### Build45 diagnostic boundary

`v4-diagnose-phone` is observability tooling around the unchanged phone decoder. The optional supplied-geometry oracle is a separate diagnostic API and is unreachable from `v4-extract-phone`. OpenCV is used only by an external laboratory helper and is not linked into PixSeal.


### Build46 qualified-handoff boundary

Build46 sits outside the production decoder. It observes already-qualified Build43 geometry and the fixed downstream quorum. A diagnostic single-candidate data/HMAC test is permitted only after freeze + held-out qualification. Optional reference geometry is comparison-only. Neither path is reachable from `v4-extract-phone`.

### Build48 diagnostic separation

Build48 reuses the Build47 extended proposal bank only in research tooling. At most two seeds per side-pair rank are selected by proposal score and refined using proposal folds. The complete refined bank is frozen before held-out/full-pilot evidence is read. HMAC is diagnostic only after qualification; SIFT/reference geometry is post-hoc only and remains outside the production dependency graph.


### Build49 diagnostic separation

Build49 does not move geometry. It computes only public/proposal-fold observables over a fixed extended bank. The CLI accepts no secret key. Held-out/full-pilot values are annotations after proposal ranks are frozen, and SIFT/reference error is computed later by the lab script only.


### Build50 diagnostic separation

Build50 reuses only research-only Build47/48 components. The existing proposal score selects at most four seeds per side-pair and the Build48 local refinement uses proposal folds only. `seed_rank_within_pair` lets the lab report compare top2/top4 nested subsets without a second search. Held-out/full-pilot values cannot create or move geometry; HMAC is post-qualification; SIFT/reference geometry remains outside the PixSeal production dependency graph.


### Build51 diagnostic separation

Build51 adds observability around the existing Build41 local-refinement objective without altering that objective. Top4 seed selection remains the unchanged raw proposal ranking. The exact coordinate-descent attempts and a fixed local stencil are generated using proposal folds only; the complete geometry set is frozen before held-out validation is annotated. Full-pilot/HMAC remains limited to original/final seed states, and SIFT/reference geometry stays outside the PixSeal dependency graph and is used only by the private post-hoc report.

### Build64 qualified production boundary

Build63 is the first research snapshot to recover B/mild with an authenticated HMAC-positive state while preserving the proposal-only geometry barrier. Build64 promotes that mechanism only as an **additive final smartphone fallback**. Every previously qualified Build44 path runs first and returns before Build64. When those paths fail, Build64 regenerates the bounded Build63-derived proposal-only bank, freezes the entire bank, applies held-out/full-pilot qualification, and only then attempts the unchanged protected-frame decoder and HMAC in deterministic bank order. Secret key, payload, ECC and HMAC cannot create, move, rank or retain Build64 geometry. The complete retained nine-photo gate passed under Go 1.26.0, so Build64 superseded Build44 at that checkpoint. Build66 later preserved the same recovery semantics exactly and qualified ordered-parallel decode; Build68 preserved both while reusing the post-freeze pixel plane; Build71, Build73, Build75 and Build76 preserved those semantics while improving public-only scheduling. Build76 is the current qualified smartphone baseline.

### Build75 freeze scheduling boundary

Build75 does not change the Build47 search graph. Structural lines, pair scores, stable pair ranking and cells remain serial and identical. Only the already-defined independent basin calls are executed by a bounded worker pool; their outputs are stored by frozen task index and committed serially in historical order before Build48 seed selection and the qualified Build73 scheduler continue. This keeps computation order separate from logical geometry order.
