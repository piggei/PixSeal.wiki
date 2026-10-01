# PixSeal Wiki

**Current qualified smartphone baseline:** Build75.  
**Current development snapshot:** Build76, ordered generation-two parallel performance candidate.

Build76 keeps Build75 ordered-parallel freeze and all protected-data semantics unchanged; it moves only the public geometry scheduling barrier from `sibling2` to `sibling1`, with deterministic ordered commit before the already-qualified gen3/gen4 pools.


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

- **Current development snapshot:** `v0.3.0-build76` — ordered generation-two parallel performance candidate over qualified Build75
- **Stable release baseline:** `v0.2.0`
- **Format v3:** implemented, interoperable, and frozen as the compatibility baseline
- **Format v4:** experimental branch focused on blind physical recovery
- **Scanner path:** blind physical scanner recovery is qualified
- **Smartphone path:** Build75 is the qualified Go 1.26.0 baseline. Build76 is the active scheduling-only candidate; it keeps Build75 ordered-parallel freeze and all downstream semantics unchanged while moving the public geometry barrier to generation two.
- **Current qualified smartphone baseline:** **Build75**. Two independent retained Go 1.26.0 gates preserve exact semantics. Full-matrix mean is 836,722.5 ms (~1.252x / -20.1% versus retained Build73). `B/mild` averages 202,688.5 ms and remains 79,259 / 937 / 935 / 691 / 2,120,047 with HMAC/payload PASS; `B/angle` averages 251,578 ms and remains 334,857 / 6,198 / 0 and REJECT. See [[Build75 Ordered Basin Parallel|Build75-Ordered-Basin-Parallel]].
- **Build74 closed profiling checkpoint:** the retained Go 1.26.0 gate is 9/9 semantic-equivalence PASS. Deep-case freeze totals are 54.9–62.1 s; basin generation alone consumes 42.9–47.7 s (~77–79%) across exactly 16 tasks (4 production, 4 depth, 8 all-pairs), while pair scoring is the main remaining serial freeze cost. See [[Build74 Build47 Freeze Profiling|Build74-Build47-Freeze-Profiling]].
- **Current research snapshot:** **Build76** keeps the qualified Build75 freeze unchanged, moves the public geometry barrier to `sibling1`, evaluates generation-two subtrees in one bounded pool and commits strictly by original task index before unchanged gen3/gen4 pools. See [[Build76 Ordered Generation2 Parallel|Build76-Ordered-Generation2-Parallel]].

Build43 preserves the Build41/42 path and adds a bounded side-pair geometry fallback only after Build41 rejects. Build44 does not retune that algorithm: it introduces project-controlled deterministic JPEG ingest and promotes Go 1.26.0 after the historical matrix passes. Build64 preserves those paths and adds the qualified deep fallback: `A/front` authenticates through Build43, `A/mild` through the existing Build42 data-list path, `A/angle` plus `B/front` through the existing direct Build41 path, `B/mild` through Build64, and `B/angle` remains rejected.

Build43 final qualification completed on 2026-09-23 with **62 all-test targets**: release baseline PASS, qualification corpus PASS, and four intentionally visible research-only reds. Build44 then closed the Go 1.26 JPEG reproducibility issue: both deterministic JPEG tests and the complete private smartphone physical gate pass under Go 1.26.0.

Build63 is closed as `fourth-pair-continuation-recovery`: B/mild freezes 937 continuation states, 935 qualify and exactly one authenticates; the HMAC-positive state has proposal 0.302815, validation 0.240486 and post-hoc oracle error 28.868 px. B/angle freezes 6198 states with 0 qualified/authenticated. **Build64 became the qualified deep-recovery baseline at that checkpoint**: the complete nine-photo gate passed under Go 1.26.0, preserving every historical Build44 PASS path, authenticating B/mild through the deep fallback and keeping B/angle plus all controls rejected. Build66 later superseded Build64 after an exact-equivalence performance gate.

**Build65 closed as exact-equivalence PASS but was not promoted.** Build66 kept that proven seed-parallel geometry and added deterministic ordered-parallel decode of qualified protected-data candidates. The same-host Go 1.26.0 gate reproduced all Build64/65 semantic counters and outcomes exactly; B/mild improved from 828036 ms to 544038 ms (1.522x, -34.3%) and the full nine-photo matrix improved by 8.3%. **Build66 became the qualified ordered-parallel milestone. Build68 then qualified exact pixel-plane reuse. Build69/70 localized the remaining geometry critical path, and two independent Build71 gates preserved exact semantics while reducing the full matrix to 1,233,478 / 1,263,623 ms from the retained Build68 reference 1,902,847 ms. Build71 became the qualified ordered-generation-four milestone; two later Build73 gates preserved exact semantics and promoted Build73 at that checkpoint; Build75 subsequently superseded it after two further exact-equivalence performance gates.**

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
