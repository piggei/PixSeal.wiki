# Command-Line Reference

## Native Android GUI

```sh
make gui-test
make gui-run
make gui-android
```

The Fyne module is isolated under `gui/`; Android packaging needs SDK/NDK/JDK and pinned Fyne tools. Local test APK: `dist/PixSeal-build105-android-arm64.apk`. It runs standalone on Android ARM64 and has no server or Internet permission. Real-device tests remain pending. See [Build105](Build105-Native-Android-GUI).

## Build104 public candidate commands

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build104-fixed-block-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build104-fixed-block-benchmark
```

The candidate is test-only, with no CLI extraction alias. Both benchmark sessions are complete; the performance/allocation criterion failed. These commands reproduce public decision evidence and do not qualify a runtime. Existing outputs are refused; `V4_BUILD104_BENCH_DIR` selects a new destination. See [Build104](Build104-Fixed-Block-Reader).

## Build103 fresh-process diagnostic commands

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build103-preemption-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build103-preemption-profile
```

The source gate includes a public lossless-snapshot/mutation test and real fresh-process smoke tests in both runtime conditions. The private study uses unchanged retained inputs and a single binary; existing outputs are refused. All profiles, snapshots and logs remain private. `V4_PHONE_BUILD103_PROFILE_DIR` selects another output. The diagnostic flag is confined to study children; it is not a production setting. See [Build103](Build103-Preemption-Attribution-Control).

## Build100 closed experimental commands

`v4-extract-phone-build100` pins the unqualified, non-promoted pair-scoring experiment. Normal production remains Build98. The following reproduce source/benchmark/retained evidence, not a new qualification:

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build100-pair-scoring-paired-profile
```

Existing output is preserved; choose a fresh `V4_BUILD100_BENCH_DIR` or `V4_PHONE_BUILD100_PROFILE_DIR` for another run. The physical target is prepared but deferred: no Build100 physical campaign was run. See [Build100](Build100-Ordered-Parallel-Pair-Scoring).

## Build99 observability commands

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build99-qualified-pipeline-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build99-qualified-pipeline-profile
```

These measure unchanged qualified Build98; they do not select a new runtime. Use `V4_PHONE_BUILD99_PROFILE_DIR` for an additional retained run; existing output is refused.

## Build98 qualified commands

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build98-gen3-fetch-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build98-phone-physical-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build98-phone-production-integration-test
```

The pinned-alias physical target preserves the historical qualification path; the normal-command integration writes a separate artifact. Both are already qualified, and future runs are requalification. See [Build98](Build98-Exact-Generation3-Fetch-Extension).

## Completed Build94–97 research gates

Normal `v4-extract-phone` uses qualified Build98; `v4-extract-phone-build98` pins the same implementation and `v4-extract-phone-build93` pins the previous baseline. Build94/96 are observability-only; Build95/97 are closed, non-promoted experiments. These commands reproduce their evidence rather than select a new production baseline:

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build94-qualified-pipeline-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build94-qualified-pipeline-profile
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-gen4-luminance-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-gen4-luminance-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build95-paired-profile
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build96-gen4-retained-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build96-gen4-retained-profile
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-benchmark
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build97-gen4-probe-fetch-paired-profile
```

Outputs publish under the corresponding private `build94-profile/`, `build95-benchmark/`, `build95-paired-profile/`, `build96-profile/`, `build97-benchmark/` and `build97-paired-profile/` directories within `v4-phone private/`. Preserve independent runs in separate external archives; keep internal harness directory names unchanged. See the dedicated [Build94](Build94-Qualified-Build93-Pipeline-Profiling), [Build95](Build95-Exact-Gen4-Luminance-Plane), [Build96](Build96-Gen4-Retained-Bottleneck-Profiling) and [Build97](Build97-Gen4-Probe-Fetch-Extension) pages for final decisions. Neither Build95 nor Build97 advanced to complete nine-photo promotion tests.

## Build93 previous-qualified commands

Normal `v4-extract-phone` now executes qualified Build98. `v4-extract-phone-build93` is retained as an explicit Build93-pinned alias for regression/requalification.

```bash
make clean
make v4-build93-residue-reuse-test
make v4-build93-residue-reuse-benchmark
make v4-build93-phone-physical-test
```

`v4-build93-phone-physical-test` is a compatibility alias for `v4-build93-phone-production-integration-test` in the current source.

The public benchmark evidence is written under `v4-phone private/build93-benchmark/`. The original promotion matrices were retained separately; the historical Build93 integration target exercises normal `v4-extract-phone` and writes `v4-phone private/build93-production-integration/`. That integration gate completed 9/9 on 2026-10-16 and records `gate_purpose=production-entrypoint-integration`. Build93 passed its two independent promotion matrices and is now the previous qualified smartphone baseline.

## Build92 profiling targets

At the Build92 checkpoint, its Makefile profiling targets added no end-user CLI command and `v4-extract-phone` still executed the qualified Build90 runtime:

```bash
make clean
make v4-build92-qualified-pipeline-test
make v4-build92-qualified-pipeline-profile
```

Artifacts are written under `v4-phone private/build92-profile/`. Build92 is observability-only and has no physical promotion target.

## Build91 profiling targets

Build91 adds Makefile profiling targets, not a new end-user CLI command:

```bash
make v4-build91-paired-test
make v4-build91-paired-physical-profile
```

The paired profiler writes `v4-phone private/build91-paired-profile/`. At the Build91 checkpoint the normal `v4-extract-phone` command exercised Build90; Build93 later superseded it. Build84 is an earlier qualified baseline.

> **Historical Build89 note:** at that checkpoint `v4-extract-phone` used qualified Build84 and Build89 added derived pipeline telemetry only. Build90 later superseded Build84.

## Build89 profiling commands

```bash
make clean
make v4-build89-full-pipeline-test
make v4-build89-full-pipeline-profile
```

Artifacts are written under `v4-phone private/build89-profile/`. There is no Build89 promotion target because runtime behavior is unchanged.

## Build88 candidate commands

```bash
make v4-build88-direct-rgb-test
make v4-build88-direct-rgb-benchmark
# physical only after benchmark review
make v4-build88-phone-physical-test
```

## Build87 profiling commands

```bash
make clean
make v4-build87-rgb-luma-bilinear-test
make v4-build87-rgb-luma-bilinear-profile
```

The profile is public/deterministic and writes its artifacts under `v4-phone private/build87-profile/`. No Build87 physical gate exists or is required because the user-facing recovery algorithm is unchanged.

## Build86 closed benchmark commands

```bash
make v4-build86-dct-hoist-test
make v4-build86-dct-hoist-benchmark
```

These remain reproducibility commands for the closed negative experiment. Do not run the Build86 physical target: the qualified-host benchmark criterion failed.

## Build85 profiling commands — completed

```bash
make clean
make v4-build85-qualified-sampler-test
make v4-build85-qualified-sampler-profile
```

Build85 changed observability only. Both gates passed on the qualified host and selected Build86 from the promoted Build84 reader profile.

## Build83 profiling commands

The user-facing phone command remains `v4-extract-phone`, and in Build83 it uses the qualified Build76 deep fallback again. Build83 profiling is offline-only.

```bash
make clean
make v4-build83-projective-sampler-test
make v4-build83-projective-sampler-profile
```

The profile target uses only public deterministic benchmark data and writes `build83-benchmark.txt`, `build83-cpu.pprof`, `build83-pprof-top.txt`, metadata and inliner evidence under `v4-phone private/build83-profile/`. Build82 remains in source only as closed exactness evidence and a benchmark comparator.

## Build73 ordered generation-three parallel gates

```bash
make v4-build73-phone-gen3-parallel-test
make v4-build73-phone-physical-test
```

Build73 is a historical qualified scheduling milestone; Build76 is the historical generation-two baseline, Build84 is an earlier qualified RGB-fetch baseline, Build90 is the previous qualified smartphone baseline, and Build93; Build98 is current. Build73 preserves Build71 semantics while moving one public-only scheduling barrier earlier. Deep-fallback diagnostics add `build73-gen3-parallel:` telemetry for prefix2/gen3/gen4 worker counts, task counts, phase wall/worker times and gen3 min/median/max work. The physical gate writes `v4-phone private/build73-diagnostics/build73-phone-gen3-parallel.tsv` and `.md`. Two independent retained Go 1.26.0 runs passed exact equivalence and reproduced the performance gain.

## Build72 prefix profiling gates

```bash
make v4-build72-phone-prefix-profile-test
make v4-build72-phone-physical-test
```

Build72 preserves the qualified Build71 path and adds `build72-prefix-profile:` telemetry: prefix seed min/median/max time/evals/inputs, stage-evaluation and stage-worker-time CSVs, and the deterministic maximum-evaluation prefix seed with per-stage eval/state/time CSVs.

## Build71 performance gates

```bash
make v4-build71-phone-gen4-parallel-test
make v4-build71-phone-physical-test
```

These commands validate exact seed reassembly and rerun the retained nine-photo reproducibility gate for the qualified Build71 ordered generation-four scheduler. Deep-fallback diagnostics add:

```text
build71-gen4-parallel: attempted=true prefix-workers=... gen4-workers=... gen4-tasks=... geometry-plane-prep-ms=... geometry-freeze-ms=... prefix-wall-ms=... prefix-worker-ms=... gen4-wall-ms=... gen4-worker-ms=... gen4-min-ms=... gen4-median-ms=... gen4-max-ms=... gen4-min-evals=... gen4-max-evals=... gen4-min-bank=... gen4-max-bank=...
```

## Build70 research gates

```bash
make v4-build70-phone-seed-genealogy-test
make v4-build70-phone-physical-test
```

These commands profile the dominant geometry seed on the private retained smartphone corpus. Build70 is diagnostic only; at the Build70 checkpoint, Build68 was the qualified baseline.

## Build64 phone recovery telemetry

`v4-extract-phone` now contains the Build64 production-candidate fallback after all Build44-qualified paths. When reached it emits `build64-recovery:` telemetry with seeds, geometry evaluations, frozen bank size, qualified count, decode/list work and authentication status. The deep geometry bank is proposal-only and frozen before qualification/HMAC.

## `v4-diagnose-phone-fourth-pair-escape`

Research-only Build63 command: `v4-diagnose-phone-fourth-pair-continue`. Reproduces the complete Build62 blind bank, continues every retained fourth-pair state with bounded proposal-only 1px coordinate descent, and retains every accepted intermediate. The full geometry bank is frozen before qualification/HMAC; oracle geometry is not accepted by the command.

## `v4-diagnose-phone-third-pair-sibling`

Research-only Build61 command. Reproduces the complete Build60 blind bank and evaluates all independent +/-1 px coordinate siblings from every retained post-third-pair continuation state against the identical frozen parent. Only proposal-improving siblings are retained. The full geometry bank is frozen before qualification/HMAC; oracle geometry is not accepted by the command.

```sh
pixseal v4-diagnose-phone-third-pair-sibling -in phone.jpg -key "a long secret" -width 1632 -height 1632 -json
```

## `v4-diagnose-phone-third-pair-continue`

Research-only Build60 command. Reproduces the complete Build59 blind bank and continues every retained third-pair state with bounded proposal-only 1 px coordinate descent, retaining every accepted intermediate. The full geometry bank is frozen before qualification/HMAC; oracle geometry is not accepted by the command.

```bash
pixseal v4-diagnose-phone-third-pair-continue -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

## `v4-diagnose-phone-third-pair-escape`

Research-only Build59 command. Reproduces the Build58 blind bank, probes all 16 independent +/-1 px one-coordinate neighbors around every frozen second-pair sibling, and applies the bounded coupled pair stencil only at proposal-local siblings. Geometry generation/ranking is proposal-only; qualification/HMAC follow the freeze barrier.

```bash
pixseal v4-diagnose-phone-third-pair-escape -in phone.jpg -key "..." -width 1632 -height 1632 -json
```


This page summarizes the main PixSeal commands. Exact option help is always available from the executable.

## Stable Format v3 commands

### `embed`

Hide an authenticated message in an image.

```sh
pixseal embed -in photo.png -out sealed.png -key "a long secret" -message "hidden message" -profile auto
```

Profiles: `auto`, `robust`, `balanced`, `capacity`.

The public CLI accepts finite embedding strengths from **4 through 120**. The default is 24 when `-strength` is omitted.

### `extract`

Recover and authenticate a Format-v3 payload.

```sh
pixseal extract -in sealed.png -key "a long secret"
```

Use `-raw` when only payload bytes should be written to stdout.

### `analyze`

Inspect carrier geometry and request an advisory profile recommendation.

```sh
pixseal analyze -in photo.png -message "hidden message"
pixseal analyze -in photo.png -bytes 18
```

Recommendations are heuristics, not recovery guarantees.

### `capacity`

Show usable Format-v3 payload capacity.

```sh
pixseal capacity -in photo.png
pixseal capacity -in photo.png -details
```

### `diagnose`

Expose research geometry/lattice diagnostics.

```sh
pixseal diagnose -in capture.jpg
pixseal diagnose -in capture.jpg -json
pixseal diagnose -in capture.jpg -key "a long secret" -json
```

Diagnostic geometry evidence never authenticates a watermark. A valid Format-v3 HMAC remains the success criterion.

## Experimental Format v4 commands

### `v4-embed`

Create an experimental Format-v4 carrier.

```sh
pixseal v4-embed \
  -in photo.png \
  -out sealed-v4.png \
  -key "PixSeal-v4-TestKey-2026" \
  -message "physical test" \
  -profile robust
```

### `v4-extract`

Decode an already aligned native Format-v4 lattice.

```sh
pixseal v4-extract -in sealed-v4.png -key "PixSeal-v4-TestKey-2026"
```

### `v4-extract-projective`

Use the experimental projective/crop recovery path for controlled physical acquisitions.

```sh
pixseal v4-extract-projective \
  -in acquired-image.png \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 \
  -height 1632
```

`-width` and `-height` describe the block-aligned digital carrier **before printing**, not the acquired image dimensions.

### `v4-extract-scanner`

Run the qualified Build37 blind scanner path. The acquisition must contain the complete printed artwork with visible paper around it.

### `v4-extract-phone`

Run the current smartphone decoder. The historical Build41/42/43/44-qualified paths execute first; if they do not recover the frame, the qualified deep Build76 recovery family is reached. In the Build83 snapshot the deep fallback is the qualified Build76 implementation again. Build83 profiling is offline-only and does not alter `v4-extract-phone`.

```text
Build41 / Build42 / Build43 historical phone paths
  → deterministic Build44 JPEG ingest
  → if still rejected: qualified Build76 deep public-geometry recovery
       → FREEZE complete geometry bank
       → held-out/full-pilot qualification
       → ordered protected-data decode
  → HMAC final authentication
```

The complete artwork and visible paper are part of the input contract.

## Important experimental rule

Format-v4 geometry is selected from public structure/pilot evidence only. The protected frame, secret key, ECC result, and HMAC do not participate in geometry ranking.


## Build toolchain note

For Build44, compile/test through `make`. The Makefile selects qualified Go 1.26.0, while PixSeal itself owns JPEG decoding through `internal/jpeglegacy`. See [Go Toolchain and JPEG Reproducibility](Go-Toolchain-and-JPEG-Reproducibility).


## `v4-diagnose-phone` (Build45 research)

```bash
pixseal v4-diagnose-phone -in PHONE.jpg -key KEY -width 1632 -height 1632 -json
```

Reports the stopping stage of the unchanged Build44 production phone path. A lab-only external quadrilateral can be supplied with `-oracle-quad-json FILE -oracle-only`; that mode is diagnostic and never a production fallback.


## `v4-diagnose-phone-handoff` (Build46 research)

```bash
pixseal v4-diagnose-phone-handoff -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

Reports Build41/Build43 counts, the unchanged production quorum (two qualified geometries for direct acceptance; three for Build42), and diagnostic-only single-candidate data results for geometries that already passed held-out qualification. `-oracle-quad-json` is comparison-only and never guides blind search.

## `v4-diagnose-phone-refine`

Build48 research-only diagnostic. Accepts `-in`, `-key`, canonical `-width`/`-height`, and optional `-json`. It selects at most two seeds per side-pair rank using proposal score only, performs bounded proposal-only local projective refinement, freezes all refined candidates, then reports pre/post held-out/pilot qualification and diagnostic HMAC for post-qualified candidates. It is not a production fallback.


## `v4-diagnose-phone-ranking` (Build49 research)

```bash
pixseal v4-diagnose-phone-ranking -in phone.jpg -width 1632 -height 1632 -json
```

Measures proposal-only ranking observables across the fixed Build47 extended bank. The command deliberately accepts no key. Candidate ranks are frozen before held-out/full-pilot qualification is annotated; oracle/error analysis is performed only later by the private lab script.


## `v4-diagnose-phone-refine4` (Build50 research)

```bash
pixseal v4-diagnose-phone-refine4 -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

Selects up to four seeds per side-pair using the unchanged raw proposal score and applies the same proposal-only local projective refinement as Build48. The refined bank is frozen before held-out/full-pilot qualification; the key is used only for diagnostic HMAC after qualification. The command never uses SIFT/reference geometry. The private Build50 script generates the oracle only after both blind JSON files exist.


## `v4-diagnose-phone-surface` (Build51 research)

```bash
pixseal v4-diagnose-phone-surface -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

Selects the same blind top4-per-side-pair seeds as Build50, records every actually evaluated proposal-only Build41 coordinate-descent move, and samples a fixed local proposal stencil around each unrefined seed. All generated geometry is frozen before held-out validation annotation. Full-pilot qualification and diagnostic HMAC are evaluated only on original/final seed states. The command accepts no reference/oracle geometry; the private Build51 script generates SIFT/reference geometry only after both blind JSON files exist.


## `v4-diagnose-phone-restart` (Build52 research)

```bash
pixseal v4-diagnose-phone-restart -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

Uses the exact Build50/51 blind top4 seed bank and unchanged proposal score. For every untouched seed it reports the ordinary Build41 coarse-to-fine endpoint plus an independent proposal-only `2 px -> 1 px` fine restart, retaining the seed and every accepted intermediate restart state. The complete state bank is frozen before held-out/full-pilot qualification; HMAC is diagnostic and post-qualification only. The command accepts no SIFT/reference geometry. The private Build52 script creates the oracle only after both blind restart JSON files exist.


## `v4-diagnose-phone-pair-escape` (Build53 research)

```bash
pixseal v4-diagnose-phone-pair-escape -in phone.jpg -key "..." -width 1632 -height 1632 -json
```

Uses the unchanged Build50/51/52 blind top4 seed bank and Build41 proposal score. For every seed it retains the proposal-only 2 px accepted-state roots, probes each root with the complete +/-1 px single-coordinate stencil, and runs the 112-combination coupled +/-1 px two-coordinate stencil only when the root has zero single-coordinate proposal improvements. At most eight proposal-improving pair states per root are retained by proposal rank alone. The complete bank is frozen before held-out/full-pilot qualification; HMAC is diagnostic and post-qualification only. The command accepts no SIFT/reference geometry; the private Build53 script creates the oracle only after both blind pair-escape JSON files exist.


## Build54 post-pair continuation diagnostic

```bash
pixseal v4-diagnose-phone-pair-continue \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

This research-only command reproduces the frozen Build53 pair bank and continues every retained pair state with bounded 1 px proposal-only coordinate descent, retaining every accepted intermediate before held-out qualification or diagnostic HMAC. Reference/oracle geometry is not accepted by the command.


## Build55 continuation sibling-stencil diagnostic

```bash
pixseal v4-diagnose-phone-sibling-stencil \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

This research-only command reproduces the Build54 continuation bank, freezes each retained continuation state as a parent, and evaluates all 16 independent +/-1 px coordinate siblings from that exact parent. Proposal-improving siblings are frozen before held-out/full-pilot qualification or diagnostic HMAC. The command accepts no SIFT/reference geometry; the private Build55 script generates oracle geometry only after both blind sibling-stencil JSON files exist.


## Build56 research diagnostic

```bash
pixseal v4-diagnose-phone-sibling-pair-escape \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

This research-only command reproduces the Build55 blind bank, classifies every frozen sibling against all 16 independent +/-1 px coordinate moves using the unchanged proposal score, and applies a bounded coupled two-coordinate pair stencil only to proposal-local siblings. Qualification/HMAC are downstream of the frozen geometry bank and SIFT/reference evidence remains post-hoc.

## Build57 research diagnostic

```bash
pixseal v4-diagnose-phone-sibling-pair-continue \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

This research-only command reproduces the complete Build56 blind bank and continues every retained second-pair state with bounded proposal-only 1 px coordinate descent, retaining every accepted intermediate. Qualification/HMAC are downstream of the frozen geometry bank and SIFT/reference evidence remains post-hoc.



## Build58 research diagnostic

```bash
pixseal v4-diagnose-phone-second-pair-sibling \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

This command reproduces the complete Build57 blind bank and evaluates every independent +/-1 px sibling from each retained post-second-pair continuation state. Geometry is frozen before qualification/HMAC; no reference/oracle input is accepted.


## Build65–69 deep-recovery scheduling and profiling telemetry

The `v4-extract-phone` interface is unchanged. When the deep Build64 recovery path is reached, stderr keeps the semantic `build64-recovery:` line. Build65 adds seed scheduling telemetry:

```text
build65-parallel: attempted=true workers=N order=seed-stable
```

Build66 additionally reports ordered parallel data scheduling:

```text
build66-decode-parallel: attempted=true workers=N order=candidate-stable-batches
```

Build67 keeps those lines unchanged and adds observability only when deep recovery runs:

```text
build67-profile: attempted=true total-ms=... geometry-ms=... plane-prep-ms=... qualification-ms=... decode-wall-ms=... physical-decode-candidates=... speculative-candidates=... physical-profiles=... physical-list-frames=... sampling-worker-ms=... list-worker-ms=...
```

Build68 keeps the semantic Build64/65/66 lines unchanged and, when its qualified deep path runs, adds:

```text
build68-plane-reuse: attempted=true total-ms=... geometry-ms=... plane-prep-ms=... qualification-ms=... decode-wall-ms=... physical-decode-candidates=... speculative-candidates=... physical-profiles=... physical-list-frames=... sampling-worker-ms=... list-worker-ms=...
```

The Build68 line reports the qualified plane-reuse path that reuses the already-built post-freeze pixel plane during full-pilot qualification. It does not introduce a new score, threshold or candidate order.

Build69 keeps all qualified Build68/Build66 semantic lines unchanged and adds geometry-generation timing only:

```text
build69-geometry-profile: attempted=true plane-prep-ms=... freeze-ms=... seed-wall-ms=... seed-worker-ms=... seed-min-ms=... seed-median-ms=... seed-max-ms=... seed-min-evals=... seed-max-evals=... seed-min-bank=... seed-max-bank=...
```

The Build69 line is observational. It measures the unchanged freeze and seed-parallel geometry work and must not be interpreted as a new geometry decision path.

`workers=0` is expected when a fallback bank has no qualified protected-data candidates.

This line describes scheduling only; it does not indicate a new geometry score, bank, qualification rule or authentication path.


## Build74 freeze profiling

The `v4-extract-phone` interface remains unchanged. Build74 adds observability-only stderr telemetry when the deep path reaches the Build47 freeze. Use the retained physical gate rather than parsing ad-hoc timing for qualification:

```bash
make v4-build74-phone-freeze-profile-test
make v4-build74-phone-physical-test
```

Build74 does not alter geometry ranking, bank order, qualification, protected-data decode, or HMAC semantics.


## Build75 ordered-parallel basin candidate

The `v4-extract-phone` command-line interface remains unchanged. When the deep path reaches Build75, stderr adds `build75-basin-parallel:` telemetry with basin worker/task counts, basin wall/worker time and tier-specific worker/evaluation totals. Use the retained gate:

```bash
make v4-build75-phone-basin-parallel-test
make v4-build75-phone-physical-test
```

Build75 changes only public-only basin scheduling; frozen-bank commit remains historical and deterministic.

## Build76 research qualification targets

```bash
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

The latter writes `v4-phone private/build76-diagnostics/build76-phone-gen2-parallel.tsv` and `.md`.


## Build76 qualification/reproducibility target

```bash
make v4-build76-phone-gen2-parallel-test
make v4-build76-phone-physical-test
```

The physical target stages its diagnostics in a temporary directory and publishes `build76-phone-gen2-parallel.tsv`, `.md` and logs only after the complete 9/9 gate passes. This prevents an interrupted rerun from destroying the previous complete artifact.


## Build77 generation-four profiler

`v4-extract-phone` in the Build77 snapshot preserves the qualified Build76 recovery and emits an additional `build77-gen4-profile:` diagnostic line when the deep path runs. It reports gen4 task/worker counts, `single4`/`pair4`/`continuation4` calls, outputs, evaluations, cumulative worker milliseconds and deterministic dominant-task details.
## Build78 research targets

```bash
make v4-build78-phone-continuation4-profile-test
make v4-build78-phone-physical-test
```

`v4-extract-phone` in the Build78 snapshot emits `build78-continuation4-profile:` telemetry only when the deep phone fallback is reached.



## Build79 FoldScore kernel profiler

`v4-extract-phone` in the Build79 snapshot preserves qualified Build76 recovery semantics and emits an additional `build79-foldscore-profile:` line only on the deep fallback. It reports exact FoldScore/tile/pilot/block counters plus deterministic sampled block-read timing and post-result `mapPoint` / luminance-sampling / DCT replay timing.

```bash
make v4-build79-phone-foldscore-profile-test
make v4-build79-phone-physical-test
```

Diagnostics: `v4-phone private/build79-diagnostics/build79-phone-foldscore-profile.tsv` and `.md`. Build79 is profiling-only; Build76 remained qualified at that historical checkpoint.

## Build80 exact local luminance-cache experiment (rejected)

`v4-extract-phone` in the Build80 snapshot keeps the qualified Build76 geometry stream and changes only continuation4 FoldScore projective block sampling. Small mapped source rectangles use an exact FoldScore-local luminance cache; footprints larger than 196 source pixels fall back to the historical block reader. Stderr adds `build80-luminance-cache:` accounting for reads, cache hits, fallbacks, failures, prepared cache pixels and maximum cached area.

```bash
make v4-build80-phone-luminance-cache-test
make v4-build80-phone-physical-test
```

Diagnostics: `v4-phone private/build80-diagnostics/build80-phone-luminance-cache.tsv` and `.md`. Build80 preserved semantics but regressed physical performance and is closed as rejected; Build76 remained qualified then, followed by Build84, Build90 and Build93, followed by current qualified Build98.

## Build81 exact luminance-LUT experiment

Build81 is closed as semantic PASS / non-promoted. Two independent Go 1.26.0 physical runs preserved the exact Build76 matrix and deep counters, but the performance result was not material or repeatable. Historical targets remain available for reproducibility:

```bash
make v4-build81-phone-luminance-lut-test
make v4-build81-phone-physical-test
```

## Build82 specialized exact inline sampler

`v4-extract-phone` in the Build82 snapshot preserves qualified Build76 geometry and protected-data semantics. Only continuation4 FoldScore projective block reading incorporates the exact body of `samplePlaneLuminance`; `homography.mapPoint` remains a normal call. Stderr adds:

```text
build82-inline-sampler: attempted=true fold-scores=... block-reads=... block-success=... block-failed=...
```

Use the retained gates rather than ad-hoc timing for qualification:

```bash
make clean
make v4-build82-phone-inline-sampler-test
make v4-build82-phone-physical-test
```

Diagnostics: `v4-phone private/build82-diagnostics/build82-phone-inline-sampler.tsv` and `.md`. Build82 later completed two exact physical runs but was not promoted for performance; Build76 remained qualified until Build84 superseded it.


### Build93 qualified phone path

Build93 exact protected-residue reuse is the previous qualified smartphone baseline. Normal `v4-extract-phone` uses Build98. `v4-extract-phone-build93` accepts the same options and pins the Build93 path for regression/requalification. For current normal-command integration use `make v4-build98-phone-production-integration-test`; the old Build93 physical target exercises the normal command and is not a Build93-pinned requalification.

## Build101 runtime-effects observability

Build101 adds Make targets, not a new extraction command. Normal `v4-extract-phone` still uses qualified Build98; `v4-extract-phone-build100` stays explicitly unpromoted.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build101-runtime-effects-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build101-runtime-effects-profile
```

The default private output is `v4-phone private/build101-runtime-effects`; existing output is refused and failed staged evidence is preserved. See [Build101](Build101-Runtime-Effects-Observability) for separate timing/attribution methods and completed results.

## Build102 frozen Gen4 replay

Build102 adds research Make targets and no new extraction command. Normal `v4-extract-phone` remains qualified Build98.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build102-frozen-gen4-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build102-frozen-gen4-profile
```

The private default output is `v4-phone private/build102-frozen-gen4-replay`; existing evidence is refused and failed runs are preserved uniquely. The Linux-only retained study uses live process CPU, qualified bank references, two prefix origins and one shared vector/raster per case. Timing/profile rows remain separate; no key or protected decode is needed. See [Build102](Build102-Frozen-Gen4-Replay) for complete results and limits.
