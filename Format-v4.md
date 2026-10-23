# Format v4

Format v4 is PixSeal's experimental physical-channel branch. It was introduced to provide an **absolute public pilot** that can drive geometry recovery without using secret or authenticated payload content as an oracle.

## Design goals

The v4 branch preserves several project-level principles:

- geometry must be recoverable from public evidence;
- proposal and validation evidence must be separated;
- negative controls are mandatory;
- HMAC remains the final authentication criterion;
- the data channel should not be redesigned when evidence shows geometry is the blocker;
- private physical corpora are qualification material, not a training set to memorize.

## Current architecture

```text
physical acquisition
      ↓
public pilot / structural geometry
      ↓
geometry qualification
      ↓
data-plane DCT margins
      ↓
soft Hamming
      ↓
frame decoding
      ↓
HMAC authentication
```

## Major milestones

- **Build24–30:** pilot search, geometry research, and pilot identity lock
- **Build31:** first authenticated v4 frame and encoder
- **Build34:** authenticated MQ projective recovery
- **Build35:** public projective API/CLI and physical-fixture protocol
- **Build36:** reliability-aware soft Hamming for the physical channel
- **Build37:** blind scanner registration and first scanner HMAC PASS
- **Build38:** smartphone carrier strengthened to robust strength 48
- **Build39:** blind smartphone projective-registration checkpoint
- **Build40:** bounded pilot-only residual field
- **Build41:** blind smartphone basin recovery closes the first staged A/B milestone
- **Build42:** qualified-bank/list data recovery closes A/mild after geometry qualification
- **Build43:** proposal-only side-pair fallback closes A/front

## What remains stable through Build44

Build43/44 do **not** change:

- Format-v4 wire format;
- locked public pilot identity;
- 1120-position data partition;
- Hamming(7,4);
- whitening/HMAC domains;
- robust smartphone strength 48;
- canonical 1632×1632 smartphone carrier;
- Build40 residual model;
- frozen Format-v3 core.

## Proposal / held-out discipline

A recurring lesson in v4 research is that maximizing aggregate pilot correlation can overfit geometry. Build41 therefore uses a deterministic 3-way spatial split: two thirds are proposal evidence, while one third remains completely held out until the proposal shortlist is frozen.

Held-out evidence may qualify or rank frozen candidates. It may not generate new geometry.

## Current physical status

The scanner channel is qualified. The current qualified smartphone baseline is [Build98](Build98-Exact-Generation3-Fetch-Extension), with Build93 previous. A/front, A/mild, A/angle, B/front and B/mild authenticate; all three controls and B/angle reject. Two independent complete nine-photo promotion matrices and a separate normal-command integration passed 9/9 expected outcomes under Go 1.26.0. B/angle remains an open blind-registration case. See [Smartphone Recovery](Smartphone-Recovery).

## Build44 deterministic ingest

Build43 physical JPEG qualification was pinned to Go 1.25.1 because Go 1.26 replaced `image/jpeg` and changed the raster of the canonical smartphone JPEG corpus. Build44 resolves that input-decoder boundary with project-controlled deterministic JPEG ingest and qualifies Go 1.26.0. This is not a Format-v4 change. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).
