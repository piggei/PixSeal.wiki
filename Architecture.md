# Architecture

PixSeal separates the **hidden-data format**, **geometric recovery**, **error correction**, and **authentication** layers so that each can be tested independently.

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

The v4 branch has progressed from pilot design to authenticated framing, projective recovery, scanner recovery, smartphone channel strengthening, residual correction, Build41 blind smartphone basin recovery, Build42 post-geometry list decoding, and Build43 side-pair geometry fallback.

## Portability boundary

The steganography/watermarking engine is kept in a reusable Go package. CLI tools are one frontend; future desktop/mobile graphical interfaces are intended to share the same qualified core.

See [Portability and Future GUI](Portability-and-Future-GUI).


## Qualified image-ingest boundary

The algorithmic core is portable, but Build43 JPEG physical qualification currently depends on Go 1.25.1. Go 1.26 replaced the standard-library JPEG decoder and can produce a different raster from identical JPEG bytes. The build system therefore pins the qualified toolchain until PixSeal defines a deterministic image-ingest contract.
