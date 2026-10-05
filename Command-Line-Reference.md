## Build81 qualification commands

The active smartphone performance candidate is Build81; Build76 remains the qualified baseline. Run `make v4-build81-phone-luminance-lut-test` for deterministic regressions and `make v4-build81-phone-physical-test` for the retained nine-photo semantic/performance gate. The CLI command remains `v4-extract-phone`; Build81 is an internal recovery candidate, not a new wire format or user-facing format mode.

## Build73 ordered generation-three parallel gates

```bash
make v4-build73-phone-gen3-parallel-test
make v4-build73-phone-physical-test
```

Build73 is a historical qualified scheduling milestone; Build76 is the current qualified smartphone baseline. Build73 preserves Build71 semantics while moving one public-only scheduling barrier earlier. Deep-fallback diagnostics add `build73-gen3-parallel:` telemetry for prefix2/gen3/gen4 worker counts, task counts, phase wall/worker times and gen3 min/median/max work. The physical gate writes `v4-phone private/build73-diagnostics/build73-phone-gen3-parallel.tsv` and `.md`. Two independent retained Go 1.26.0 runs passed exact equivalence and reproduced the performance gain.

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

# Command-Line Reference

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

Run the current Build44 smartphone path (Build43 geometry/data behavior with deterministic JPEG ingest):

```text
Build41 structural/global geometry
  → if rejected: Build43 side-pair proposal bank
  → FREEZE
  → held-out pilot qualification
  → direct data decode / Build42 qualified-bank list fallback
  → optional Build40 residual fallback
  → HMAC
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

Diagnostics: `v4-phone private/build79-diagnostics/build79-phone-foldscore-profile.tsv` and `.md`. Build79 is profiling-only; Build76 remains qualified.

## Build80 exact local luminance-cache candidate

`v4-extract-phone` in the Build80 snapshot keeps the qualified Build76 geometry stream and changes only continuation4 FoldScore projective block sampling. Small mapped source rectangles use an exact FoldScore-local luminance cache; footprints larger than 196 source pixels fall back to the historical block reader. Stderr adds `build80-luminance-cache:` accounting for reads, cache hits, fallbacks, failures, prepared cache pixels and maximum cached area.

```bash
make v4-build80-phone-luminance-cache-test
make v4-build80-phone-physical-test
```

Diagnostics: `v4-phone private/build80-diagnostics/build80-phone-luminance-cache.tsv` and `.md`. Build80 is a performance candidate; Build76 remains qualified until two independent retained physical runs reproduce exact semantics and material speedup.

