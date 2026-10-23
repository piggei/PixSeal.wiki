> **Current status (2026-10-23): Build98 is the qualified smartphone baseline; Build93 is previous. Normal `v4-extract-phone` uses Build98 and its separate production integration passed 9/9.** Build98 changes only Generation3 scoring by reusing the qualified Build84 exact reader; Build90 qualification and Build93 protected-residue reuse remain intact. See [Build98](Build98-Exact-Generation3-Fetch-Extension). Earlier build-specific sections below describe historical checkpoints.

# Go Toolchain and JPEG Reproducibility

## Current qualified boundary and latest documented tests

Build93 was qualified on **Go 1.26.0**. Its two independent nine-photo promotion matrices and the separate 2026-10-16 production-entry-point integration matrix all passed exact semantics. The completed Build94–97 source, benchmark and retained-profile evidence also uses the qualified Go 1.26.0/i3-13100T host.

Build94/96 changed observability only; Build95/97 were not promoted. These checkpoints do not change the deterministic JPEG decoder or the qualified compiler boundary established by Build44. Use `PIXSEAL_GO_TOOLCHAIN=go1.26.0` with the documented Makefile gates. See [Testing and Qualification](Testing-and-Qualification) and [Build97](Build97-Gen4-Probe-Fetch-Extension).

## Qualified Build43 toolchain

PixSeal v0.3.0-build43 is physically qualified with **Go 1.25.1**.

To reproduce the historical Build43 source snapshot, use:

```sh
make
make v4-build43-phone-physical-test
make all-test ALL_TEST_REPORT=report_build_43.txt
```

The **Build43 snapshot Makefile** selected `GOTOOLCHAIN=go1.25.1`, verified the toolchain, and always rebuilt `dist/pixseal` before a build-dependent physical gate. This prevented a stale executable compiled with a different Go release from being silently reused. The current Build44+ source selects Go 1.26.0 instead.

In the Build43 snapshot, `build-windows.bat` also selected Go 1.25.1. The final Build43 report was produced on a host running Go 1.26.0 while the repository selected Go 1.25.1 for qualification, confirming that host and qualified toolchains are cleanly separated.

## What changed in Go 1.26

Go 1.26 replaced the standard-library JPEG encoder and decoder with new implementations. The official release notes warn that code expecting bit-for-bit JPEG encoder/decoder output may need to be updated:

https://go.dev/doc/go1.26#image/jpeg

That change is observable in PixSeal's physical corpus.

For the canonical private `phone-a-mild.jpg` (source SHA-256 `e2993c77aef3ec917d564b674f1250072bb786dcd69cb0e7f6719d51cffe0403`), identical JPEG bytes decode to different Y/Cb/Cr planes:

```text
Go 1.25.1
Y  e7635474904ae14d0ed2a2fcae6ef2305993120cfe050e13ce5df3b0d9fc541e
Cb dd2b5afb6ecca2a013bbb2414dacf2f379cc9b886af424d39cf38319f63544f6
Cr ce188a4c30f6e827f50b15cfd277f7702aa633112ee2f6458289459b2a8d9e23

Go 1.26.0
Y  21bf5b4092e030629e9f6c78f89a7292abeeeb4de0f5af7f63cb7aa088f7ab6d
Cb 865839f3869d6a2943a122e21d23000732ecea5b79f563e8ace3ed0c3ec6dc9e
Cr 687fdd7ce7b7a768593a3641721d783a019dfc72d85681fb8d2de7b66b329eec
```

The raster difference is small in visual terms but sufficient to change the public-structure/pilot geometry scores of the borderline A/mild acquisition. The same Build43 source on the same host:

```text
Go 1.26.0  → A/mild geometry/HMAC FAIL
Go 1.25.1  → A/mild HMAC PASS (v4-b38-phone-a)
```

## Interpretation

This is an **input-decoder/toolchain reproducibility issue**, not evidence that Format-v4, Hamming/ECC, HMAC, or the Build43 side-pair model is wrong.

Build43 therefore does not retune geometry to compensate for Go 1.26's different JPEG raster. The qualified policy is instead:

- build/test with Go 1.25.1;
- keep the watermark/data format unchanged;
- treat Go 1.26+ JPEG physical recovery as unqualified;
- solve deterministic image ingest in a later build with dedicated cross-toolchain/platform raster fixtures.

## Why this matters for portability

PixSeal's Go core still cross-compiles for Linux, Windows, Android and iOS. However, source portability does not automatically guarantee bit-identical image decoding across standard-library versions. Physical qualification therefore includes the image decoder/toolchain as part of the reproducible environment until PixSeal owns a stable ingest contract.

## Build44 resolution and qualification

Build44 removes the standard-library JPEG dependency from the physical path. JPEG bytes are decoded by PixSeal's vendored pure-Go `internal/jpeglegacy` package, derived from the pre-Go-1.26 decoder family and protected by deterministic fixture hashes.

On the Surface/WSL2 qualification host, both explicit Go 1.26 tests passed:

```text
make v4-build44-go126-jpeg-compat-test      PASS
make v4-build44-go126-phone-physical-test  PASS
```

The private physical matrix remained unchanged: controls 3/3 reject; A/front, A/mild, A/angle and B/front authenticate; B/mild/B-angle remain informational rejects. Therefore **Go 1.26.0 is the qualified Build44 toolchain**. Normal `make build` and `make all-test` now select Go 1.26.0.

Go 1.25.1 remains documented only as the historical Build43 qualification reference.
