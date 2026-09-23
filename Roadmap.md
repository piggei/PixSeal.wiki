# Roadmap

PixSeal development follows qualification evidence rather than a fixed feature checklist.

## Current priorities after Build44

### Broaden blind smartphone robustness

Build43 closes `A/front` while preserving the qualified A/mild/A-angle/B-front paths and all three control rejections. The remaining marked research cases are:

- `B/mild`;
- `B/angle`.

Future geometry work must preserve:

- all three control rejections;
- `A/front` Build43 HMAC PASS;
- `A/mild` Build42 HMAC PASS;
- `A/angle` and `B/front` Build41 HMAC PASS;
- Build37 scanner qualification;
- frozen Format-v3 behavior;
- locked Format-v4 pilot and data-channel definitions.

### Deterministic JPEG ingest — completed in Build44

Build43 discovered that Go 1.26's replacement `image/jpeg` decoder produces a different raster for the canonical smartphone JPEG corpus. Build44 now owns JPEG decoding through a deterministic pure-Go legacy decoder and has physically qualified Go 1.26.0 on the unchanged smartphone matrix. No geometry retuning was used to compensate for the upstream decoder change.

### Avoid unnecessary carrier changes

Current evidence does not justify increasing smartphone strength above 48 or redesigning the data channel. Several reference-assisted diagnostics and the Build41–43 physical PASS cases show that usable signal already survives.

### Maintain portability

The reusable core must continue to compile for Linux, Windows, Android, and iOS targets.

### Build a graphical frontend

A future GUI is planned, particularly for mobile use. It should remain a frontend over the qualified Go core rather than a separate algorithm implementation.

## Explicit non-goals for the next step

Do not reopen these areas without new evidence:

- Format-v3 wire format;
- locked v4 pilot identity;
- v4 whitening/HMAC domains;
- Hamming ECC solely because a geometry case fails;
- smartphone strength above 48 solely to compensate for registration;
- HMAC-guided geometry selection;
- memorization of the private physical corpus.


## Active: Build49

1. Inspect the single held-out-qualified Build43 candidate in `B/mild` without changing production quorums.
2. Test that candidate alone only after freeze + held-out qualification, using the unchanged Build42 list decoder as diagnostic evidence.
3. Measure post-hoc candidate-to-oracle corner distance only after blind output has been written.
4. Decide whether the next bounded geometry experiment should find a second independent basin or improve the precision of the surviving basin.
5. Keep `B/angle` informational while confirming whether it shows the same mechanism.


### Build46 — qualified singleton handoff

Build45 is complete as a diagnostic decomposition: B/mild and B/angle each retain exactly one held-out-qualified Build43 candidate, while the reference-assisted oracle authenticates both captures. Build46 keeps all production thresholds frozen and determines whether that singleton itself authenticates after qualification. If it does, the next geometry experiment should seek a second independent qualified basin; if it does not, oracle distance will decide whether the surviving basin needs precision/refinement work.


### Build47 — frozen candidate bank observability

Observe three deterministic Build47 proposal tiers without changing production: exact Build43 production, deeper cells on the same selected side pairs, then lower-ranked side pairs. B/mild remains primary; B/angle informational. Improvement in tier 2 points to cell-depth pruning; improvement only in tier 3 points to side-pair ranking; no improvement points to basin generation/refinement.

### Build48 — proposal-only local projective refinement

Use the corrected Build47 extended bank only as a proposal source. Select at most two seeds per side-pair rank using proposal score, run bounded eight-coordinate local refinement on proposal folds, freeze the refined bank, then evaluate held-out/full-pilot qualification. B/mild is primary: determine whether the 34.049 px all-pair basin can converge toward a few-pixel mapping and authenticate without weakening gates. B/angle remains informational.


### Build49 — proposal-ranking observability

Freeze the Build47 extended bank and measure public proposal-only observables/ranks for every candidate. Determine where the B/mild oracle-nearest candidate falls under raw proposal and under top 2/4/6/8 per-pair selection, and whether fold agreement/tile consistency/pair or cell scores rank it materially better. No key or oracle may participate in blind ranking.
