# Portability and Future GUI

Go is an intentional architectural choice for PixSeal, not just an implementation convenience.

## Reusable core

The steganography/watermarking engine is kept in a reusable Go package so the same implementation can be compiled for multiple target platforms instead of maintaining separate algorithm ports.

Build44 qualification checks the reusable core, using the qualified Go 1.26.0 toolchain, on:

```text
linux/amd64
windows/amd64
android/arm64
ios/arm64
```

All four targets pass.


## Build44 toolchain qualification

Source portability and physical JPEG reproducibility remain separate concerns. Build44 resolves the latter by owning JPEG decoding through `internal/jpeglegacy`; Go 1.26.0 is now physically qualified on the canonical smartphone matrix. The Makefile and Windows build script select Go 1.26.0 explicitly. The core continues to cross-compile for Linux, Windows, Android and iOS. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).

## Desktop CLI

The current user interface is command-line based. Desktop build helpers can produce CLI binaries for the supported desktop targets.

## Planned graphical frontend

The long-term product goal is a graphical interface, especially for smartphones and tablets. The intended workflow is closer to:

```text
choose or capture image
       ↓
embed or extract message
       ↓
present result and diagnostics
```

rather than exposing shell commands to normal mobile users.

The GUI is intentionally kept outside the algorithmic core so CLI tools, future Android/iOS applications, and other frontends can share the same qualified Go implementation.

Mobile packaging, permissions, camera/gallery integration, and final UI technology remain future work. Current Android/iOS qualification proves **core portability**, not the existence of a finished mobile application.
