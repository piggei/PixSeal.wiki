# Build105 — native Android GUI

Build105 adds a standalone Android ARM64 application written in Go with Fyne2.8.2. It runs the unchanged v4 engine on the phone, with no PC/server at runtime and no Internet permission in the Android manifest. App ID: `io.github.piggei.pixseal`. The root CLI module has no new graphical dependencies; `gui/` is a separate module.

The Italian UI selects a JPEG/PNG using Android's document picker, creates and verifies a v4 PNG for printing, reads either that aligned PNG or a photograph of its print, displays only authenticated messages, and exports PNG/secret-free JSON trial reports. It shows activity/elapsed time, allows one job at a time and clears stale payload output before each trial. Keys and message content are not persisted in preferences or reports. Only canonical image dimensions are remembered.

New carriers are prepared to at most1632px on the long edge, block-aligned, strength48, automatic profile, then authenticated by an aligned round trip. Acquired photos use the pinned JPEG decoder and reach Build98 without adapter resizing/re-encoding. Imports are limited to64MiB/24MP; canonical photo dimensions to4MP. The first app imports already captured photos; an integrated camera is not included.

Service, authentication/privacy, GUI state/layout/race and inherited CLI/frozen-core/pilot tests passed. The ARM64 APK is built and its ZIP/signature/permissions verified; the package is locally signed for development testing and includes component notices. Actual installation, file dialogs, keyboard/lifecycle and physical photo qualification on a real Android device remain pending. The interface images below are software-rendered Fyne widget previews, not phone screenshots.

![Read workflow](images/gui-build105-read.png)

The app guide is [gui/README.md](https://github.com/piggei/PixSeal/blob/main/gui/README.md); build with `make gui-android`, test with `make gui-test`. Local output: `dist/PixSeal-build105-android-arm64.apk` plus SHA256. Keep the ignored local signing keystore for future test updates.

The qualified desktop phone algorithm remains Build98 / previous Build93. Android ARM64 is a new experimental target and has not inherited physical qualification automatically. B/angle is still unresolved. Next: establish the known baseline on the user's Android phone, then target B/angle recovery while preserving the five known successes and three negative-control rejections. The previous proposed speed-microbenchmark branch is superseded by this user priority.
