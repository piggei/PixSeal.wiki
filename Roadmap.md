## Current — Build64

Qualify the Build64 deep-recovery production candidate on the complete retained nine-photo corpus. Build63 is closed as `fourth-pair-continuation-recovery`: B/mild 937/935/1 frozen-qualified-authenticated, B/angle 6198/0/0. Build64 must preserve every existing Build44 PASS without invoking the fallback, recover B/mild through the new fallback, and keep all controls plus B/angle rejected. Build44 remains the production baseline until that matrix passes.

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


## Current Build64 question

Can the blind recovery demonstrated by Build63 be promoted as a final production fallback without regressing the qualified matrix? Build64 must leave the existing Build41/43, Build42 and residual paths first and unchanged; freeze the complete deep geometry bank before qualification/HMAC; recover B/mild exactly; keep B/angle and all controls rejected; and preserve every existing A/front/A/mild/A/angle/B/front PASS without invoking the new fallback. See [[Build64 Deep Recovery Candidate|Build64-Deep-Recovery-Production-Candidate]].

## Historical: Build58

1. Keep production Build43/42, Build44 qualification, strength 48, pilot, ECC/Hamming, whitening/HMAC domains and all qualification/quorum thresholds frozen.
2. Treat Build56 as closed: B/mild is `sibling-pair-qualified-gain` with a qualified 28.514 px second-pair state and no HMAC; B/angle target is `sibling-pair-not-triggered`.
3. Reproduce the complete Build56 blind bank without changing proposal score, sibling generation or second-pair retention.
4. Continue **every retained Build56 second-pair state** with the established bounded 1 px proposal-only coordinate descent for at most eight passes.
5. Retain every accepted proposal-improving intermediate rather than privileging the endpoint.
6. Freeze the complete B/mild+B/angle second-pair + continuation bank before held-out/full-pilot qualification; keep HMAC downstream and SIFT/reference oracle post-hoc.
7. Use B/mild as the primary gate and B/angle as informational. Do not promote any Build58 result directly; a production candidate must separately re-pass the full Build44 physical gate.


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

Build53 is complete. The qualified B/mild root emits four proposal-improving pair states, all four remain qualified, and the best post-hoc pair geometry reaches 31.842 px; no HMAC succeeds. B/angle is `pair-not-triggered`. See [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]].

### Build54 — post-pair continuation

Build54 is complete. B/mild retains 34 continuation states and reaches a held-out-qualified 30.539 px intermediate, but no state authenticates; B/angle is `continuation-not-triggered`. The trajectory exposes coordinate-order bias in the Gauss-Seidel continuation. See [[Build54 Post-Pair Continuation|Build54-Post-Pair-Continuation]].

### Build55 — continuation sibling stencil

Build55 is complete. On the qualified Go 1.26.0 host, B/mild target candidate 10 freezes 91 proposal-improving siblings and reaches a held-out-qualified 29.778 px state from its exact 30.539 px continuation parent while proposal improves `0.257772 -> 0.266832`; HMAC remains false. B/angle remains `sibling-not-triggered`. Across the complete blind banks, B/mild freezes 93 siblings (76 qualified, 0 authenticated) and B/angle freezes 106 (0 qualified, 0 authenticated). See [[Build55 Continuation Sibling Stencil|Build55-Continuation-Sibling-Stencil]].

## Historical Build58 question

Build57 has closed with a qualified 26.968 px B/mild continuation state and no HMAC. Build58 asks whether **coordinate order** still hides useful proposal-improving geometry after that continuation. Every retained Build57 continuation state receives the complete independent +/-1 px sibling stencil from the same frozen parent. No oracle, qualification or HMAC signal may guide sibling generation or retention. See [[Build58 Second-Pair Sibling Stencil|Build58-Second-Pair-Sibling-Stencil]].
