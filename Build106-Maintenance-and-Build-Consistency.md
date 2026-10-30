# Build106 — maintenance and build consistency

2026-10-30 · source snapshot `v0.3.0-build106`.

The audit found inconsistent Android build numbers: VERSION/buildinfo/manifest and the existing APK were105, FyneApp.toml was107, and the package script hard-coded105. Build106 aligns source metadata and derives APK arguments/filenames from VERSION. Packaging now runs in a temporary copy because Fyne mutates its configuration; final validation requires the expected application ID, versionName, versionCode106 and ARM64 target before updating dist. Source/package mismatch regressions and an injected packaging failure verify rejection and source/output preservation.

The source README/design/architecture and Wiki FAQ/onboarding/portability pages now describe the existing native Android app rather than a planned GUI.

`make gui-test`, static analysis/release unit gates and `make release-check` pass, including inherited Build98 exactness/race, frozen v3 and v4 pilot locks. Digital round trips pass on two eligible sources across three profiles. Bounded transformation checks give66 PASS,33 size-bound SKIPs, zero failures/timeouts/errors. Linux/Windows/Android/iOS core compilation passes. These are source/build checks; the historical private physical matrix was not rerun.

The locally signed `dist/PixSeal-build106-android-arm64.apk` passes ZIP/library/notices, alignment, v1/v2/v3 signatures, version identity and no-Internet checks. Its certificate matches Build105. Linux/Windows/macOS CLI builds are also produced. See [source audit and artifact hashes](https://github.com/piggei/PixSeal/blob/main/docs/V4_BUILD106_MAINTENANCE.md) and [the Android guide](https://github.com/piggei/PixSeal/blob/main/gui/README.md).

Qualified desktop recovery remains Build98, previous Build93. Android real-device installation/providers/lifecycle/memory and photographic qualification remain pending; B/angle remains unresolved. There is no algorithm change or new physical qualification claim.

## Local cleanup

Following verification, remove the superseded Build105 APK, stale build leftovers and large extracted evidence files whose hashes match the intact retained ZIP archives. Original images, signing material, build tools and Build106 artifacts remain. Restore archived members before historical checks that require extracted test binaries/snapshots. Approximately 232 MB is reclaimed in the project and 1.07 GB in the temporary verification cache; the source audit records restoration details.
