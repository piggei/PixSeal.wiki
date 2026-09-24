# Build54 Post-Pair Continuation

Build54 is the current **research snapshot**. **Build44 remains the latest qualified milestone.** It changes no production decoder behavior.

## Why Build54 exists

The qualified Build53 host run confirms `pair-qualified-gain` on B/mild. Candidate 10 (`top+left`, side-pair rank 3, seed rank 3) contains one 1 px coordinate-local 2 px root at 32.442 px. Build53 retains four proposal-improving coupled pair states from that root, and all four pass the unchanged held-out qualification. Pair rank 2 (`corner-1-y -1` + `corner-2-x +1`) improves proposal and reduces post-hoc oracle error to 31.842 px. No pair state authenticates. The B/angle target remains `pair-not-triggered`.

Build53 proves that a coupled move can cross the first coordinate-local barrier, but it treats each pair state as an endpoint. Build54 asks what happens if ordinary proposal-only refinement resumes after that escape.

A local deterministic design preflight, explicitly not qualification evidence, continues all four retained B/mild pair states. Pair rank 1 admits multiple ordinary 1 px proposal improvements; retaining intermediates exposes a held-out-qualified state near 30.539 px before later proposal ascent moves away from the oracle again. No preflight continuation state authenticates.

## Blind algorithm

For every unchanged top4-per-side-pair seed:

1. reproduce the Build53 proposal-only 2 px root path;
2. reproduce the complete +/-1 px coordinate-local probe;
3. reproduce the bounded Build53 coupled pair escape only at coordinate-local roots;
4. retain up to eight proposal-ranked pair states per root;
5. continue **every retained pair state** with fixed 1 px coordinate descent for at most eight passes;
6. retain every accepted continuation intermediate;
7. freeze the complete root/pair/continuation bank for every seed before qualification.

The greedy continuation endpoint is not privileged. Intermediate retention is part of the experiment because Build52 already showed that later proposal ascent can discard a better geometry state.

## Leakage barrier

Root generation, locality classification, pair generation/ranking and continuation use proposal/public evidence only. Held-out/full-pilot qualification is evaluated after the complete geometry bank is frozen. Diagnostic HMAC is attempted only on qualified frozen states. SIFT/reference geometry is generated only after both blind B/mild and B/angle JSON files exist and is post-hoc only.

Secret key, payload, ECC/Hamming, HMAC and reference/oracle evidence never create, trigger, move or rank geometry.

## Commands

```bash
make v4-build54-phone-pair-continuation-test
make v4-build54-phone-pair-continuation-diagnostic
```

The CLI command is:

```bash
pixseal v4-diagnose-phone-pair-continue \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

Private output belongs under `v4-phone private/build54-diagnostics/` and is never shipped.

## Interpretation

Post-hoc labels are:

- `continuation-recovery`: at least one retained continuation state authenticates;
- `continuation-qualified-gain`: proposal and oracle improve relative to the frozen parent pair state and the continuation state passes unchanged qualification, but no HMAC succeeds;
- `continuation-geometric-gain`: proposal and oracle improve but qualification fails;
- `continuation-no-oracle-gain`: accepted continuation states exist but do not improve independent geometry;
- `continuation-no-accepted-state`: a pair branch exists but continuation accepts nothing;
- `continuation-not-triggered`: the target candidate has no pair branch.

No Build54 label changes production. Even a recovery would require a separate production candidate and the complete unchanged Build44 physical gate.
