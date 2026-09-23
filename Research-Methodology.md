# Research Methodology

PixSeal's development process is intentionally conservative because geometry search can easily overfit a small physical corpus.

## 1. Separate geometry from authentication

The most important invariant is:

- public image structure and public pilot may determine geometry;
- secret key, payload/header contents, ECC result, CRC, and HMAC may not generate or rank geometry;
- HMAC is evaluated only after geometry is frozen.

This avoids turning authentication into a search oracle.

## 2. Proposal versus held-out evidence

A high aggregate pilot score can still represent a slightly wrong geometry. PixSeal therefore separates evidence used to **create** candidates from evidence used to **validate** them.

Build41 makes this especially explicit: two thirds of the public pilot generate and refine the shortlist, while one third is never sampled until the shortlist is frozen. Build43 preserves the same rule for its side-pair fallback: the complete candidate bank is frozen before held-out evidence is read.

## 3. Negative controls are first-class qualification data

The target behavior is always:

```text
control → REJECT
marked  → geometry qualifies
marked  → data decode
marked  → HMAC PASS
```

Thresholds are not tuned solely to maximize marked-image acceptance.

## 4. Private corpora are qualification sets, not training sets

The physical photographs and scans are deliberately kept private and out of release archives. Algorithms should express general structural assumptions rather than memorize nine captures or use reference originals in production decoding.

Reference-assisted geometry may be used offline as a scientific diagnostic to determine whether signal survives and where a blind stage is failing. Such a diagnostic is never counted as a blind PASS.

## 5. Change the limiting stage, not the whole system

The project repeatedly asks where failure occurs:

- no boundary / no basin → improve structural acquisition;
- correct global basin, residual helps held-out → improve residual estimation;
- stable pilot but a few protected-bit errors → investigate qualified ensemble/reliability aggregation;
- controls begin qualifying → stop and tighten geometry qualification;
- reference-assisted decode succeeds but blind decode fails → the data channel remains adequate; geometry is still the blocker.

## 6. Preserve qualified paths

New smartphone work must not regress the already-qualified scanner path, frozen v3 core, pilot identity, or earlier v4 checkpoints.

## 7. Record negative results

The source repository keeps an append-only research log so rejected experiments, threshold decisions, and dead ends are not silently repeated in later builds.


## 8. Control the build/image-decoder environment

Build43 qualification exposed a non-algorithmic confounder: Go 1.26 replaced `image/jpeg`, changing the raster obtained from identical JPEG bytes. Physical comparisons are therefore run with the pinned Go 1.25.1 toolchain until a deterministic project-controlled ingest path is qualified. Toolchain changes are treated as experimental variables, not silently mixed with geometry changes.
