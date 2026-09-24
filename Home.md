> Current research snapshot: **v0.3.0-build60**. Latest qualified production milestone: **v0.3.0-build44**.

# PixSeal

![PixSeal — Hide messages. Keep the picture.](images/pixseal-banner.png)

**Hide messages. Keep the picture.**

PixSeal is an experimental, pure-Go **robust image steganography** tool for hiding short authenticated messages inside images while preserving their visual appearance as much as possible. It embeds protected payload bits in luminance DCT coefficients and investigates how well hidden data survives real-world transformations such as resizing, JPEG recompression, printing, scanning, and smartphone photography.

PixSeal is a hidden-data channel, not an ownership-marking product. Digital watermarking is the robustness mechanism; the project goal is robust steganography for short messages. PixSeal does **not** claim statistical undetectability and has not undergone a professional cryptographic or steganalytic audit.

## Where to start

- **New to PixSeal?** Read [Getting Started](Getting-Started).
- **Want the technical model?** Read [Architecture](Architecture), [Format v3](Format-v3), and [Format v4](Format-v4).
- **Interested in physical recovery?** See [Scanner Recovery](Scanner-Recovery) and [Smartphone Recovery](Smartphone-Recovery).
- **Want to understand the qualification claims?** Read [Testing and Qualification](Testing-and-Qualification), [Research Methodology](Research-Methodology), and [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).
- **Planning to reuse the code?** Read [Licensing](Licensing) first.

## Current project status

- **Current development snapshot:** `v0.3.0-build60`
- **Stable release baseline:** `v0.2.0`
- **Format v3:** implemented, interoperable, and frozen as the compatibility baseline
- **Format v4:** experimental branch focused on blind physical recovery
- **Scanner path:** blind physical scanner recovery is qualified
- **Smartphone path:** Build43 adds proposal-only side-pair recovery for `A/front`; Build44 freezes JPEG rasterization inside PixSeal and qualifies the same strength-48 matrix on Go 1.26.0: `A/front`, `A/mild`, `A/angle` and `B/front` authenticate while all three controls reject

Build43 preserves the Build41/42 path and adds a bounded side-pair geometry fallback only after Build41 rejects. Build44 does not retune that algorithm: it introduces project-controlled deterministic JPEG ingest and promotes Go 1.26.0 after the unchanged physical matrix passes. `A/front` authenticates through Build43, `A/mild` through the existing Build42 data-list path, and `A/angle` plus `B/front` through the existing direct Build41 path. `B/mild` and `B/angle` remain informational rejects.

Build43 final qualification completed on 2026-09-23 with **62 all-test targets**: release baseline PASS, qualification corpus PASS, and four intentionally visible research-only reds. Build44 then closed the Go 1.26 JPEG reproducibility issue: both deterministic JPEG tests and the complete private smartphone physical gate pass under Go 1.26.0.

Build60 is now the active research snapshot while **Build44 remains the latest qualified milestone**. Build59 is closed on the qualification host as `third-pair-qualified-gain`: B/mild freezes 180 third-pair states, 175 qualified and 0 authenticated; target candidate 10 reaches 25.407 px from its exact 27.071 px Build58 sibling parent while proposal also improves. B/angle target candidate 18 remains `third-pair-not-triggered`; its complete Build59 bank contains 914 third-pair states and none qualifies. Build60 now continues every frozen Build59 third-pair state with bounded proposal-only 1 px coordinate descent, retaining every accepted intermediate. Qualification/HMAC remain downstream and SIFT/reference geometry remains post-hoc.

## Core design rule

PixSeal deliberately separates geometry recovery from authentication:

```text
physical/digital acquisition
        ↓
public structure / public pilot
        ↓
geometry qualification
        ↓
protected DCT margins
        ↓
ECC / frame decoding
        ↓
HMAC authentication
```

The **public pilot may determine geometry**. Secret key, payload contents, ECC outcome, and HMAC must **not** generate, rank, refine, or select geometry. HMAC is the final authentication result, not a geometry oracle.

## Licensing

Current source distributions are **source-available for noncommercial use** under the **PolyForm Noncommercial License 1.0.0** (`PolyForm-Noncommercial-1.0.0`). Commercial use requires a separate commercial license. Historical copies already distributed under MIT retain the MIT rights granted with those copies.

See [Licensing](Licensing) for the full project policy.
