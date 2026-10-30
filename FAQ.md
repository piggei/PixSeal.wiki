# FAQ

## Is PixSeal an ownership watermark?

No. PixSeal is a robust hidden-data channel for short authenticated messages. DCT watermarking is the carrier mechanism, not a provenance or ownership protocol.

## Is PixSeal encryption?

No. The frame is authenticated and whitened, but whitening is not encryption. Encrypt sensitive content before embedding if confidentiality is required.

## Is PixSeal statistically undetectable?

No such claim is made. PixSeal has not undergone a professional steganalytic audit.

## What is the stable format?

Format v3 is the frozen compatibility baseline and the default stable path.

## What is Format v4?

Format v4 is an experimental branch designed for stronger blind physical geometry recovery using a public absolute pilot.

## Does smartphone recovery work?

The current qualified Build98 path authenticates A/front, A/mild, A/angle, B/front and B/mild under Go 1.26.0; all three unmarked controls and B/angle reject. B/mild recovery was first qualified in Build64 and is preserved by Build98. B/angle remains an open blind-registration case. Build98 passed two independent complete nine-photo qualification matrices and a later separate 9/9 normal-command integration check.

## Did Build100 replace qualified Build98?

No. [Build100](Build100-Ordered-Parallel-Pair-Scoring) passed exactness/race and showed positive whole-freeze and retained overall timing gains, but its predeclared independent unchanged-stage guard was not met. It is not promoted and no Build100 physical campaign ran. Normal `v4-extract-phone` remains qualified Build98; Build93 is previous.

## Why not simply increase embedding strength again?

Existing evidence shows that strength 48 already preserves enough information for authenticated recovery when geometry is sufficiently accurate. The current limitation is primarily blind registration, not fundamental channel capacity.

## Why is HMAC not used to choose geometry?

Using authentication to search geometry would turn the protected frame into an oracle and could overfit arbitrary candidate transforms. Geometry must qualify independently using public evidence.

## Why are some `all-test` targets red?

Four historical research suites deliberately expose known limits of older v3 geometry recovery. They are historical v3 research limits rather than Build43 smartphone regressions; the release/qualification summary reports them separately.

## Why are the physical images not in the repository?

They are private research/qualification material with separate rights and are intentionally excluded from public source archives.

## Why Go?

The goal is one reusable algorithmic core that can compile for desktop and mobile targets. Current qualification checks Linux/amd64, Windows/amd64, Android/arm64, and iOS/arm64.


## Why did Build43 require Go 1.25.1, and why does Build44 not?

Go 1.26 replaced the standard-library JPEG decoder. The same canonical smartphone JPEG bytes decode to different Y/Cb/Cr samples, enough to change a borderline physical geometry result. Build43 therefore pinned Go 1.25.1. Build44 fixes the cause by using PixSeal's deterministic `internal/jpeglegacy` decoder, and the complete physical matrix is qualified on Go 1.26.0. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).

## Is there a GUI?

Yes. Build105 introduced a standalone native Go/Fyne Android ARM64 test app, maintained in [Build106](Build106-Maintenance-and-Build-Consistency). It imports JPEG/PNG, creates and reads v4 images, and exports reports locally. Actual-device and Android photographic qualification remain pending. See [the app guide](https://github.com/piggei/PixSeal/blob/main/gui/README.md).

## Can I use PixSeal commercially?

Not under the current PolyForm Noncommercial public license. Commercial use requires a separate commercial license.

## Does Build101 promote Build100?

No. [Build101](Build101-Runtime-Effects-Observability) completes an observability-only study with 12 exact-semantic runs. Its untouched timing pass has favorable Gen4 means, while its separate instrumented pass has the opposite sign. No unique cause is established and Build100's historical decision is unchanged. Production remains qualified Build98. The proposed next study isolates an identical frozen Gen4 task replay; no Build102 runtime is implemented.

## Does Build102's A/A variation qualify an optimization?

No. [Build102](Build102-Frozen-Gen4-Replay) times identical code and shared frozen data. Its 20 exact bank replays and 3.41% / 7.14% session range/mean document measurement variation; A/B labels are not runtime variants. Those ranges are not historical confidence bounds and do not reopen Build100's decision. No HMAC/physical campaign ran, and qualified Build98 stays current.

## Does Build103 justify disabling asynchronous preemption in production?

No. [Build103](Build103-Preemption-Attribution-Control) is a completed diagnostic control with all 20 exact fresh-process replays, not a production configuration change. The predeclared material-effect rule is MIXED/UNSUPPORTED; all timing pairs, means and separate CPU profiles are retained. The flag also changes GC/stack behavior, and sample share alone does not quantify removable cost. Qualified Build98 remains the normal path.

## Does Build104's faster reader qualify a new decoder?

No. [Build104](Build104-Fixed-Block-Reader) preserves exact results and improves isolated reader means, but the prospectively fixed complete-stage/both-session/every-pair/allocation gate fails. All100 slots, 40 pairs and ten identical-code controls are retained. The candidate stays test-only; normal extraction remains qualified Build98, with Build93 previous. No private physical campaign or promotion follows.

## Does the Android app need a PC or browser?

No. Build105 is a native Go/Fyne ARM64 app; the phone performs the calculation. A computer is used to build/transfer the initial test APK, not during normal app use. The first version selects already captured JPEG/PNG photos using Android's file picker.

## Does Build105 fix B/angle or qualify Android recovery?

No. The app reuses unchanged Build98. It enables practical phone trials; actual-device/physical Android qualification and B/angle recovery remain separate pending milestones.
