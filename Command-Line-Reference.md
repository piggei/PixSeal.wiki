# Command-Line Reference

This page summarizes the main PixSeal commands. Exact option help is always available from the executable.

## Stable Format v3 commands

### `embed`

Hide an authenticated message in an image.

```sh
pixseal embed -in photo.png -out sealed.png -key "a long secret" -message "hidden message" -profile auto
```

Profiles: `auto`, `robust`, `balanced`, `capacity`.

The public CLI accepts finite embedding strengths from **4 through 120**. The default is 24 when `-strength` is omitted.

### `extract`

Recover and authenticate a Format-v3 payload.

```sh
pixseal extract -in sealed.png -key "a long secret"
```

Use `-raw` when only payload bytes should be written to stdout.

### `analyze`

Inspect carrier geometry and request an advisory profile recommendation.

```sh
pixseal analyze -in photo.png -message "hidden message"
pixseal analyze -in photo.png -bytes 18
```

Recommendations are heuristics, not recovery guarantees.

### `capacity`

Show usable Format-v3 payload capacity.

```sh
pixseal capacity -in photo.png
pixseal capacity -in photo.png -details
```

### `diagnose`

Expose research geometry/lattice diagnostics.

```sh
pixseal diagnose -in capture.jpg
pixseal diagnose -in capture.jpg -json
pixseal diagnose -in capture.jpg -key "a long secret" -json
```

Diagnostic geometry evidence never authenticates a watermark. A valid Format-v3 HMAC remains the success criterion.

## Experimental Format v4 commands

### `v4-embed`

Create an experimental Format-v4 carrier.

```sh
pixseal v4-embed \
  -in photo.png \
  -out sealed-v4.png \
  -key "PixSeal-v4-TestKey-2026" \
  -message "physical test" \
  -profile robust
```

### `v4-extract`

Decode an already aligned native Format-v4 lattice.

```sh
pixseal v4-extract -in sealed-v4.png -key "PixSeal-v4-TestKey-2026"
```

### `v4-extract-projective`

Use the experimental projective/crop recovery path for controlled physical acquisitions.

```sh
pixseal v4-extract-projective \
  -in acquired-image.png \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 \
  -height 1632
```

`-width` and `-height` describe the block-aligned digital carrier **before printing**, not the acquired image dimensions.

### `v4-extract-scanner`

Run the qualified Build37 blind scanner path. The acquisition must contain the complete printed artwork with visible paper around it.

### `v4-extract-phone`

Run the current Build44 smartphone path (Build43 geometry/data behavior with deterministic JPEG ingest):

```text
Build41 structural/global geometry
  → if rejected: Build43 side-pair proposal bank
  → FREEZE
  → held-out pilot qualification
  → direct data decode / Build42 qualified-bank list fallback
  → optional Build40 residual fallback
  → HMAC
```

The complete artwork and visible paper are part of the input contract.

## Important experimental rule

Format-v4 geometry is selected from public structure/pilot evidence only. The protected frame, secret key, ECC result, and HMAC do not participate in geometry ranking.


## Build toolchain note

For Build44, compile/test through `make`. The Makefile selects qualified Go 1.26.0, while PixSeal itself owns JPEG decoding through `internal/jpeglegacy`. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).
