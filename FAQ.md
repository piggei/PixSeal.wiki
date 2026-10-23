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

## Did the latest research replace Build93?

Yes. [Build98](Build98-Exact-Generation3-Fetch-Extension) is the current qualified baseline, with Build93 previous. Build98 improved the complete Generation3 public benchmark by 9.40%, preserved retained AB/BA semantics and completed two independent 9/9 promotion matrices plus a separate normal-command integration PASS. Build95 and Build97 remain rejected. Build99 profiles unchanged Build98; it is observability-only and does not replace the qualified algorithm.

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

Not yet. A future graphical frontend is planned, with particular attention to smartphone/tablet workflows.

## Can I use PixSeal commercially?

Not under the current PolyForm Noncommercial public license. Commercial use requires a separate commercial license.
