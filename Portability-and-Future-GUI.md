# Portability and Native GUI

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

The CLI remains available independently of the native Android app. Desktop build helpers produce CLI binaries for the supported desktop targets.

## Native Android frontend

Build105 introduced the standalone Go/Fyne Android ARM64 app; [Build106](Build106-Maintenance-and-Build-Consistency) maintains packaging and version consistency. Its `gui/` module imports an existing JPEG/PNG, creates and verifies a v4 PNG, reads original carriers or photographs, and exports images and secret-free reports. It works on the device without a PC, browser or Internet permission. See [the app guide](https://github.com/piggei/PixSeal/blob/main/gui/README.md).

The GUI calls the existing Build98 engine through a pure-Go service adapter. Its graphical dependencies stay outside the CLI module. The locally signed test APK is packaged and verified; real-device file selection/save, keyboard, lifecycle, memory and Android photographic qualification remain pending. Core cross-compilation does not establish those device results.

Integrated camera capture and an iOS application remain future work. The current Android app imports photographs already taken with the phone camera.
