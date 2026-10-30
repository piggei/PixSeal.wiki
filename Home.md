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

- **Latest documented research snapshot:** `v0.3.0-build106` — Android version/packaging consistency and documentation maintenance; actual-device qualification pending; decoder Build98 unchanged
- **Stable release baseline:** `v0.2.0`
- **Format v3:** implemented, interoperable, and frozen as the compatibility baseline
- **Format v4:** experimental branch focused on blind physical recovery
- **Scanner path:** blind physical scanner recovery is qualified
- **Smartphone path:** Build98 is qualified on Go 1.26.0; two independent promotion matrices and the separate normal-command integration each passed 9/9.
- **Current qualified smartphone baseline:** [Build98](Build98-Exact-Generation3-Fetch-Extension); Build93 is previous. The Generation3 benchmark improved 9.40% with unchanged allocations; retained AB/BA preserved exact semantics and improved the changed phase in all four pairs.
- **Build74 closed profiling checkpoint:** the retained Go 1.26.0 gate is 9/9 semantic-equivalence PASS. Deep-case freeze totals are 54.9–62.1 s; basin generation alone consumes 42.9–47.7 s (~77–79%) across exactly 16 tasks (4 production, 4 depth, 8 all-pairs), while pair scoring is the main remaining serial freeze cost. See [[Build74 Build47 Freeze Profiling|Build74-Build47-Freeze-Profiling]].
- **Latest qualification decision:** Build98 promotion and normal-command integration are complete. The archived integration evidence was verified and documented on 2026-10-23.

## Latest test and research results

| Checkpoint | Result | Consequence |
|---|---|---|
| [Build106 maintenance](Build106-Maintenance-and-Build-Consistency) | Android metadata synchronized; isolated packaging and APK identity checks | Device qualification and B/angle recovery remain pending |
| [Build105 Android GUI](Build105-Native-Android-GUI) | Native ARM64 APK and service/UI/race checks complete | Real-device trials and B/angle recovery next |
| [Build104 fixed8 reader](Build104-Fixed-Block-Reader) | Source/race and all100 public benchmark slots complete; full-stage gate fails | Not promoted; qualified Build98 remains |
| [Build103 preemption control](Build103-Preemption-Attribution-Control) | Source/race and all 20 exact fresh-process replays PASS | Material-effect rule MIXED/UNSUPPORTED; no promotion |
| [Build102 frozen Gen4 replay](Build102-Frozen-Gen4-Replay) | Source/race and all 20 ordered-bank replays PASS; A/A variation measured | Observability only; no guard change or promotion |
| [Build101 runtime effects](Build101-Runtime-Effects-Observability) | Source/race and all 12 retained semantic runs PASS; timing/attribution signs differ | Observability only; Build98 stays qualified |
| [Build100 pair scoring](Build100-Ordered-Parallel-Pair-Scoring) | Exactness/race/benchmark and 16 retained semantic runs PASS; unchanged-stage guard fails | Not promoted; no physical campaign |
| [Build99 pipeline profile](Build99-Qualified-Build98-Pipeline-Profiling) | Source and retained timing/CPU profiles PASS; exact telemetry | Select bounded six-pair scoring hypothesis; Build98 stays qualified |
| [Build98 production integration](Build98-Exact-Generation3-Fetch-Extension) | 9/9 normal-command semantic PASS; archive verified 2026-10-23 | Current qualified entry point; integration closed |
| [Build93 production integration](Build93-Exact-Protected-Residue-Reuse) | 9/9 semantic PASS through normal command, 2026-10-16 | Qualified entry-point integration closed |
| [Build94 pipeline profile](Build94-Qualified-Build93-Pipeline-Profiling) | Source/profile PASS; B/angle Gen4 106,635 ms | Selected Build95; also exposed Generation3 reader cost |
| [Build95 luminance plane](Build95-Exact-Gen4-Luminance-Plane) | Exact/race PASS; retained gain insufficient or order-sensitive | Rejected, no nine-photo promotion gate |
| [Build96 retained profile](Build96-Gen4-Retained-Bottleneck-Profiling) | Observability PASS; local reader gain did not transfer materially | Closed luminance-plane branch, selected Build97 |
| [Build97 Gen4 probe fetch](Build97-Gen4-Probe-Fetch-Extension) | Public Gen4 -6.66%; two corrected retained semantic PASS runs, unstable performance | Not promoted, no nine-photo promotion gate |

The Build97 public percentage describes its measured Generation4 benchmark. Its retained end-to-end totals are effectively neutral and do not establish a new qualified baseline.

## Earlier qualified milestones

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


## Build76 qualification summary

Two retained Go 1.26.0 runs completed the nine-photo gate with exact semantics. Full-matrix elapsed was 764,104 and 752,100 ms (758,102 ms mean) versus the Build75 qualified mean 836,722.5 ms (~1.104x / -9.4%). B/mild remains `79259 / 937 / 935 / 691 / 2120047`, physical decode `696`, speculative `5`, HMAC/payload PASS; B/angle remains `334857 / 6198 / 0`, REJECT.

A later interrupted invocation exposed a diagnostics publication weakness by truncating the already-completed TSV. The finalized Build76 gate now stages TSV/Markdown/logs and publishes them only after a complete PASS.


Build77 completed the generation-four split with a 9/9 semantic-equivalence PASS and showed that continuation4 is the largest B/angle gen4 component while the outer pool is already ~7.99x saturated. Build78 then passed 9/9 and measured FoldScore at 99.92% of B/mild and 99.91% of B/angle continuation worker time. See [Build79 FoldScore Kernel Profiling](Build79-FoldScore-Kernel-Profiling) for the completed kernel-measurement checkpoint that motivated Build80.

Build80 demonstrated that a block-local cache was counterproductive. Build81 closed with two independent 9/9 semantic PASS runs and exact deep counters but no repeatable gain; Build82 likewise closed exact but non-promoted. Build83 then measured before changing code again, selected RGB fetch/addressing, and Build84 subsequently qualified that change.


### Build93 qualified promotion

Build93 exact protected-residue reuse passed qualified Go 1.26.0 source/exactness/race, public benchmark (**4.341x** single candidate, **2.215x** batch8), and two independent retained 9/9 physical semantic gates. B/mild preserved the exact historical workload with `696` protected sampling passes and `2,086` profile derivations; the two-run mean protected decode is **11,378.5 ms** versus Build90/Build92 33,460 ms (**2.941x, -65.99%**) and deep recovery is **86,808.5 ms** versus the Build90 paired reference 118,104 ms (**-26.50%**). Build93 became qualified at that checkpoint. It is now previous to Build98; normal `v4-extract-phone` uses Build98.
