# Format v3

Format v3 is PixSeal's **implemented, interoperable, and frozen compatibility baseline**. Current v3 work is maintenance/regression only unless genuinely new independent evidence justifies reopening research.

## Core constants

```text
DCT source block                 8 x 8 pixels
logical tile                    35 x 32 blocks
logical tile positions          1120
minimum aligned embed geometry  280 x 256 pixels
maximum payload                 64 bytes
header                          8 bytes
authentication tag              8 bytes (truncated HMAC-SHA256)
ECC                             Hamming(7,4)
```

## Profiles

| Profile | Max payload | Frame bytes | Protected bits | Tile redundancy |
|---|---:|---:|---:|---:|
| robust | 16 | 32 | 448 | 2.50x |
| balanced | 32 | 48 | 672 | 1.67x |
| capacity | 64 | 80 | 1120 | 1.00x |

## Frame layout

```text
offset  size  field
0       2     magic "PS"
2       1     version/profile
3       1     actual payload length
4       4     CRC32(payload)
8       N     payload
8+N     8     truncated HMAC-SHA256(header || payload)
after   ...   zero padding to profile frame size
```

The HMAC authenticates the header and actual payload. Padding is not part of the MAC input.

## Whitening and ECC

The fixed-size profile frame is XOR-whitened with a deterministic SHA-256-derived keyed stream, then encoded with Hamming(7,4). Whitening is not encryption.

## Tile mapping

The 1120 tile positions map to protected-bit indices with a deterministic modular stride. Shorter profiles therefore receive repeated observations distributed across the same fixed tile.

## Production decoder ordering

The v3 extractor is deliberately bounded and ordered:

1. direct 8/6/4-pixel grids;
2. gated quarter turns;
3. virtual isotropic fractional scales;
4. one targeted bilinear normalization fallback;
5. early axis-aligned affine recovery;
6. two mild projective hypotheses;
7. direct lattice-basis composition bank;
8. arbitrary rotation;
9. final affine fallback.

Speculative geometry must not suppress mature recovery paths without deterministic or authenticated evidence.

## Why v3 physical research was closed

Builds 16–22 repeatedly tested whether the remaining physical failures were just an integer-cycle selection problem. Exact enumeration, held-out cross-fit, multi-partition stability, independent anchors, and a static observability audit all showed that the available public structure was not discriminative enough to safely select the absolute cycle on the physical negative control.

The conclusion was not that v3 stopped working digitally. Instead, the project stopped adding thresholds and voting rules to an evidence family that could not cleanly distinguish useful acquisitions from structured noise.

## Frozen means

- no format changes;
- no accidental encoder-fingerprint changes;
- no geometry search expansion merely to chase the private corpus;
- no HMAC/known-header oracle steering geometry;
- all historical diagnostics remain available for traceability;
- maintenance, portability, performance-preserving changes, and genuine bug fixes remain allowed.

See also [Development History](Development-History) and [Research Methodology](Research-Methodology).
