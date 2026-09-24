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


## Active: Build53

1. Keep production Build43/42, Build44 qualification, strength 48, pilot, ECC/Hamming, whitening/HMAC domains and all qualification/quorum thresholds frozen.
2. Treat Build52 as closed: B/mild is `optimizer-partial-gain` (31.747 px best retained; 32.442 px best qualified; no HMAC), while B/angle is `optimizer-no-gain`.
3. Retain the unchanged proposal-only 2 px root path from every blind top4 seed.
4. Probe every root with all +/-1 px single-coordinate moves. Trigger coupled pair scanning only when zero single-coordinate moves improve proposal.
5. At triggered roots evaluate all 112 unordered two-coordinate +/-1 px combinations and retain at most the top 8 proposal-improving states by proposal score only.
6. Freeze the complete root/pair bank before held-out/full-pilot qualification; keep HMAC downstream and SIFT/reference oracle post-hoc.
7. Use B/mild as the primary gate and B/angle as informational. Do not promote any Build53 result directly; a production candidate must separately re-pass the full Build44 physical gate.


### Build46 — qualified singleton handoff

Build45 is complete as a diagnostic decomposition: B/mild and B/angle each retain exactly one held-out-qualified Build43 candidate, while the reference-assisted oracle authenticates both captures. Build46 keeps all production thresholds frozen and determines whether that singleton itself authenticates after qualification. If it does, the next geometry experiment should seek a second independent qualified basin; if it does not, oracle distance will decide whether the surviving basin needs precision/refinement work.


### Build47 — frozen candidate bank observability

Observe three deterministic Build47 proposal tiers without changing production: exact Build43 production, deeper cells on the same selected side pairs, then lower-ranked side pairs. B/mild remains primary; B/angle informational. Improvement in tier 2 points to cell-depth pruning; improvement only in tier 3 points to side-pair ranking; no improvement points to basin generation/refinement.

### Build48 — proposal-only local projective refinement

Use the corrected Build47 extended bank only as a proposal source. Select at most two seeds per side-pair rank using proposal score, run bounded eight-coordinate local refinement on proposal folds, freeze the refined bank, then evaluate held-out/full-pilot qualification. B/mild is primary: determine whether the 34.049 px all-pair basin can converge toward a few-pixel mapping and authenticate without weakening gates. B/angle remains informational.


### Build49 — proposal-ranking observability

Freeze the Build47 extended bank and measure public proposal-only observables/ranks for every candidate. Determine where the B/mild oracle-nearest candidate falls under raw proposal and under top 2/4/6/8 per-pair selection, and whether fold agreement/tile consistency/pair or cell scores rank it materially better. No key or oracle may participate in blind ranking.


### Build50 — top-4-per-pair local refinement

Use the unchanged raw proposal ranking and retain up to four seeds per side pair so the Build49-observed B/mild rank-3 / 34.049 px basin is included without oracle guidance. Apply the same proposal-only local projective refinement as Build48, freeze the bank, then evaluate held-out qualification and diagnostic HMAC. Compare nested top2/top4 subsets from the same blind run. Production remains unchanged; B/angle remains informational.


### Build51 — local proposal-surface / refinement trajectory

Build51 is complete. For B/mild, the 34.049 px target seed ends at 43.168 px under the standard schedule, but the local stencil contains `corner-2-x +2`, which improves proposal by +0.006966 and independent oracle error by -1.607 px to 32.442 px. The result is `optimizer-opportunity`. B/angle has no better-both local point and remains `proposal-surface-misaligned` / informational. This result directly motivates Build52 rather than a proposal-score change.


### Build52 — fine restart / accepted-state retention

Build52 is complete. On the qualified Go 1.26.0 host, B/mild retains a best-oracle fine state at 31.747 px and a held-out-qualified state at 32.442 px, but no state authenticates; classification is `optimizer-partial-gain`. B/angle preserves no better-both fine state and is `optimizer-no-gain`. No Build52 change is promoted to production.

### Build53 — coupled pair escape

Build53 tests a narrower optimizer limitation under the same proposal score. It retains 2 px accepted-state roots, detects 1 px coordinate-local roots using the complete single-coordinate stencil, and only at those roots evaluates the 112 deterministic coupled +/-1 px two-coordinate combinations. Up to eight proposal-improving pair states per root are retained by proposal rank. Qualification/HMAC and oracle remain downstream. See [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]].


## Current Build54 question

Build53 is closed as `pair-qualified-gain` on B/mild without HMAC. Build54 tests whether ordinary 1 px proposal ascent, resumed after every retained pair escape and with all accepted intermediates preserved, can expose a qualified authenticated state. No score, threshold, quorum, encoder, pilot, ECC/Hamming or HMAC-domain change is in scope.
