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

Build41 reaches the first staged physical milestone on the private strength-48 corpus: all three unmarked controls reject, one A capture authenticates, and one B capture authenticates. It does not yet recover all six marked captures.

## Why not simply increase embedding strength again?

Existing evidence shows that strength 48 already preserves enough information for authenticated recovery when geometry is sufficiently accurate. The current limitation is primarily blind registration, not fundamental channel capacity.

## Why is HMAC not used to choose geometry?

Using authentication to search geometry would turn the protected frame into an oracle and could overfit arbitrary candidate transforms. Geometry must qualify independently using public evidence.

## Why are some `all-test` targets red?

Four historical research suites deliberately expose known limits of older v3 geometry recovery. In Build41 the release baseline and qualification corpus are green, while those research targets remain flagged for attention.

## Why are the physical images not in the repository?

They are private research/qualification material with separate rights and are intentionally excluded from public source archives.

## Why Go?

The goal is one reusable algorithmic core that can compile for desktop and mobile targets. Current qualification checks Linux/amd64, Windows/amd64, Android/arm64, and iOS/arm64.

## Is there a GUI?

Not yet. A future graphical frontend is planned, with particular attention to smartphone/tablet workflows.

## Can I use PixSeal commercially?

Not under the current PolyForm Noncommercial public license. Commercial use requires a separate commercial license.
