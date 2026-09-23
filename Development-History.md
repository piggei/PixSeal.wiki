# Development History

This page gives a navigable overview of PixSeal's major technical milestones. The source repository keeps the full changelog, detailed history, results, and append-only research log.

## v0.1.0

Initial robust-steganography implementation and first release line.

## v0.2.0 — stable digital baseline

Format v3 became the stable interoperability baseline, with adaptive profiles, authenticated framing, bounded digital geometry recovery, and a broad digital qualification suite.

## v0.3.0 builds 1–22 — physical observability research on v3

This sequence explored local lattice estimation, bounded projective diagnostics, phase refinement, photometric views, reliability decoding, spatial stability, smooth phase fields, blind structural observers, global discrete unwrap, held-out cross-fit, multi-partition stability, and independent cycle anchors.

The cumulative evidence showed that Format-v3 public structure was not sufficiently discriminative for safe absolute-cycle selection on the physical negative control. Build22 closed that research branch rather than adding another threshold/voting layer.

## Build23 — v3 closure and v4 foundation

Format v3 was frozen. Format-v4 pilot development moved into an isolated branch.

## Builds24–30 — public-pilot geometry research

The project established pilot search, image-channel behavior, known-geometry sampling, blind geometry proposals, unknown placement, joint affine/projective recovery, and finally locked the pilot candidate identity.

## Build31 — authenticated Format-v4 frame

The first real v4 encoder/frame arrived without replacing v3 defaults.

## Build32 — corpus governance

The active digital corpus was explicitly frozen by manifest and hash rather than discovered from arbitrary directory contents.

## Builds33–35 — projective recovery and public API

MQ projective ranking observability led to authenticated projective recovery and an explicit projective API/CLI suitable for physical qualification.

## Build36 — soft physical channel

Reliability-aware Hamming decoding was added after geometry qualification.

## Build37 — blind scanner milestone

Blind scanner registration closed the first complete physical Format-v4 path with authenticated marked images and a rejected control.

## Build38 — smartphone strength 48

Physical channel measurements showed that strength 24 was insufficient for smartphone captures even with favorable geometry. Strength 48 was selected as the next experimental carrier level.

## Build39 — blind smartphone projective checkpoint

Large smartphone captures gained bounded downsampling, artwork quadrilateral recovery, and public-pilot projective refinement.

## Build40 — pilot-only residual field

A small bounded smooth residual warp was introduced above the global homography and rejected whenever independent held-out evidence did not support it.

## Build41 — first blind smartphone A/B milestone

The global basin finder was redesigned around a structural artwork anchor, bounded eight-coordinate refinement, proposal-only shortlist construction, held-out qualification, and a diverse two-geometry ensemble.

Result: all three controls reject; `A/angle` and `B/front` authenticate blind.

See [Smartphone Recovery](Smartphone-Recovery) for the current envelope.


## Build42 — qualified-bank/list data recovery

Build42 leaves Build41 geometry unchanged and adds a bounded post-geometry data fallback over the already-qualified bank. On the qualified Go 1.25.1 path, `A/mild` authenticates while `A/angle` and `B/front` remain direct Build41 passes.

## Build43 — proposal-only side-pair smartphone recovery

Build43 adds a bounded geometry fallback only after Build41 rejects. All six unordered side pairs are considered from image structure/public-pilot proposal evidence, candidate diversity is preserved, the bank is frozen before held-out qualification, and the unchanged Build42 decoder/HMAC path handles data. `A/front` now authenticates; controls remain 3/3 reject.

Final qualification also exposed a build-toolchain boundary: Go 1.26 replaced `image/jpeg` and decodes the canonical A/mild JPEG differently enough to alter geometry. Build43 therefore pinned Go 1.25.1 rather than retuning geometry.

The final 62-target qualification report records **Release baseline: PASS** and **Qualification corpus: PASS**. Four historical research targets remain red by design to preserve visibility into known v3/experimental limits; they are not release gates.

## Build44 — deterministic JPEG ingest and Go 1.26 qualification

Build44 moves JPEG rasterization into PixSeal through the pure-Go `internal/jpeglegacy` decoder, preserving the pre-Go-1.26 raster contract independently of the compiler standard library. Public deterministic fixture tests pass under Go 1.26.0, and the unchanged private smartphone matrix also passes: controls 3/3 reject; A/front, A/mild, A/angle and B/front authenticate; B/mild/B-angle remain informational rejects. Go 1.26.0 is therefore promoted as the qualified Build44 toolchain. No Format-v4, ECC/HMAC, strength or geometry retuning is involved.


## Build45 — B/mild failure decomposition

Build45 starts from the qualified Build44/Go 1.26 deterministic-JPEG baseline and deliberately changes no production geometry or protected-data rule. It adds structured phone diagnostics plus a strictly isolated reference-assisted supplied-geometry oracle. Preliminary retained-corpus oracle runs authenticate both B/mild and B/angle exactly, moving the next research question decisively to blind geometry acquisition/ranking.


## Build46 — qualified Build43 singleton handoff

The qualification-host Build45 blind run refined both difficult marked-B failures to the same structural state: many frozen Build43 proposals, exactly one held-out-qualified geometry, and no promoted Build42 bank. This is consistent with the existing production quorums rather than proof of an implementation bug. Build46 therefore leaves the two-geometry Build43 ensemble and three-geometry Build42 bank requirements unchanged, then measures whether the already-qualified singleton can authenticate diagnostically and how far it lies from the isolated reference oracle.
