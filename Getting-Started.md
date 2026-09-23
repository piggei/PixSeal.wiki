# Getting Started

PixSeal is a command-line robust-steganography tool written in Go. The stable user-facing path is **Format v3**; Format v4 commands are explicitly experimental and are used for the current physical-channel research.

## Build from source

Build43 is qualified with **Go 1.25.1**. Use the repository Makefile:

```sh
make
```

The Makefile explicitly selects `GOTOOLCHAIN=go1.25.1`, verifies the selected toolchain, and always rebuilds `dist/pixseal`. This avoids accidentally reusing a binary compiled with Go 1.26+.

To verify the selected toolchain:

```sh
make toolchain-check
```

If you deliberately invoke Go directly, use:

```sh
GOTOOLCHAIN=go1.25.1 go build -o pixseal ./cmd/pixseal
```

Go 1.26 replaced `image/jpeg`; the canonical smartphone JPEG corpus decodes to different pixels under Go 1.26.0 and is not a qualified Build43 physical toolchain. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).

The Go program itself has no external runtime dependencies. ImageMagick and GNU `timeout` are required only by the shell robustness suites.

## Embed a message with Format v3

```sh
pixseal embed \
  -in photo.png \
  -out sealed.png \
  -key "a long secret" \
  -message "hidden message" \
  -profile auto
```

`auto` chooses the most robust profile that can hold the payload.

## Extract and authenticate

```sh
pixseal extract -in sealed.png -key "a long secret"
```

The authenticated payload is written to stdout. Diagnostics are written to stderr.

For scripts or multiline payloads:

```sh
pixseal extract -in sealed.png -key "a long secret" -raw
```

`-raw` writes only authenticated payload bytes to stdout, without an added newline.

## Payload profiles

| Profile | Maximum payload | Protected frame | Hamming-coded bits | Tile redundancy |
|---|---:|---:|---:|---:|
| `robust` | 16 B | 32 B | 448 | 2.50x |
| `balanced` | 32 B | 48 B | 672 | 1.67x |
| `capacity` | 64 B | 80 B | 1120 | 1.00x |

Payload limits are measured in bytes, not Unicode characters.

## Input/output behavior

- Decoded input formats: PNG and JPEG
- Detection is based on file content rather than filename extension
- Output is PNG
- Transparent input is flattened against white
- 16-bit PNG input becomes 8-bit output
- EXIF, XMP, comments, and ICC/profile metadata are not preserved
- JPEG EXIF Orientation is not automatically applied by Go's decoder

The CLI rejects inputs above **300,000,000 decoded pixels**. Some generated geometry candidates use a stricter 50,000,000-pixel search bound.

## Experimental Format v4

Format v4 exists alongside v3 and does not silently replace it. The main commands are documented in [Command-Line Reference](Command-Line-Reference) and the design is described in [Format v4](Format-v4).

## Next reading

- [Command-Line Reference](Command-Line-Reference)
- [Architecture](Architecture)
- [Security Model](Security-Model)
