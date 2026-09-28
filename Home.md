> Current development snapshot: **v0.3.0-build71** (ordered generation-four parallel performance candidate). Latest qualified production milestone: **v0.3.0-build68**.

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

- **Current development snapshot:** `v0.3.0-build71` — ordered generation-four parallel performance candidate over Build68
- **Stable release baseline:** `v0.2.0`
- **Format v3:** implemented, interoperable, and frozen as the compatibility baseline
- **Format v4:** experimental branch focused on blind physical recovery
- **Scanner path:** blind physical scanner recovery is qualified
- **Smartphone path:** Build68 is the qualified Go 1.26.0 baseline. It preserves the Build66/Build64 recovery semantics exactly, including the historical `A/front`, `A/mild`, `A/angle` and `B/front` paths, authenticated `B/mild` deep recovery, all three control rejections and the `B/angle` rejection, while reusing the post-freeze pixel plane during full-pilot qualification.
- **Active research:** Build70 completed with semantic-equivalence PASS and localized the critical path: generation four contributes 56.5% of dominant-seed work on `B/mild` and 73.4% on `B/angle`. Build71 freezes those independent subtrees in original order, evaluates them with one bounded global worker pool, and commits strictly by frozen index. Build68 remains the qualified baseline. See [[Build71 Ordered Generation-Four Parallel|Build71-Ordered-Generation4-Parallel]].

Build43 preserves the Build41/42 path and adds a bounded side-pair geometry fallback only after Build41 rejects. Build44 does not retune that algorithm: it introduces project-controlled deterministic JPEG ingest and promotes Go 1.26.0 after the historical matrix passes. Build64 preserves those paths and adds the qualified deep fallback: `A/front` authenticates through Build43, `A/mild` through the existing Build42 data-list path, `A/angle` plus `B/front` through the existing direct Build41 path, `B/mild` through Build64, and `B/angle` remains rejected.

Build43 final qualification completed on 2026-09-23 with **62 all-test targets**: release baseline PASS, qualification corpus PASS, and four intentionally visible research-only reds. Build44 then closed the Go 1.26 JPEG reproducibility issue: both deterministic JPEG tests and the complete private smartphone physical gate pass under Go 1.26.0.

Build63 is closed as `fourth-pair-continuation-recovery`: B/mild freezes 937 continuation states, 935 qualify and exactly one authenticates; the HMAC-positive state has proposal 0.302815, validation 0.240486 and post-hoc oracle error 28.868 px. B/angle freezes 6198 states with 0 qualified/authenticated. **Build64 became the qualified deep-recovery baseline at that checkpoint**: the complete nine-photo gate passed under Go 1.26.0, preserving every historical Build44 PASS path, authenticating B/mild through the deep fallback and keeping B/angle plus all controls rejected. Build66 later superseded Build64 after an exact-equivalence performance gate.

**Build65 closed as exact-equivalence PASS but was not promoted.** Build66 kept that proven seed-parallel geometry and added deterministic ordered-parallel decode of qualified protected-data candidates. The same-host Go 1.26.0 gate reproduced all Build64/65 semantic counters and outcomes exactly; B/mild improved from 828036 ms to 544038 ms (1.522x, -34.3%) and the full nine-photo matrix improved by 8.3%. **Build66 became the qualified ordered-parallel baseline. Build67 then identified repeated pixel-plane materialization as the dominant B/mild qualification cost. Two independent Build68 gates preserved exact semantics and reduced B/mild qualification to 58,374 / 64,253 ms from Build67 307,583 ms. Build68 is now the current qualified smartphone baseline.**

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
