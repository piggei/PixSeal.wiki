# Build54 Post-Pair Continuation

Build54 is a completed **research-only optimizer diagnostic**. **At this research checkpoint, Build44 was the latest qualified milestone.** It changed no production decoder behavior.

## Why Build54 exists

The qualified Build53 host run confirms `pair-qualified-gain` on B/mild. Candidate 10 (`top+left`, side-pair rank 3, seed rank 3) contains one 1 px coordinate-local 2 px root at 32.442 px. Build53 retains four proposal-improving coupled pair states from that root, and all four pass the unchanged held-out qualification. Pair rank 2 (`corner-1-y -1` + `corner-2-x +1`) improves proposal and reduces post-hoc oracle error to 31.842 px. No pair state authenticates. The B/angle target remains `pair-not-triggered`.

Build53 proves that a coupled move can cross the first coordinate-local barrier, but it treats each pair state as an endpoint. Build54 asks what happens if ordinary proposal-only refinement resumes after that escape.

The qualified Go 1.26.0 host run confirms that behavior: B/mild retains 34 continuation states, and pair-rank-1 continuation reaches a held-out-qualified state at 30.539 px before later proposal ascent moves away from the oracle again. No continuation state authenticates. The B/angle target remains `continuation-not-triggered`.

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


## Qualification-host result — 2026-09-24

- **B/mild:** candidate 10 retains one coordinate-local root, four Build53 pair states and 34 continuation states. The best qualified continuation is pair-rank-1 state 7 at **30.539 px**, improving its 32.447 px parent by 1.908 px. Proposal is `0.257772`, validation is `0.110310`, and HMAC remains false. Classification: `continuation-qualified-gain`.
- **B/angle:** the target candidate has no Build53 pair branch, so continuation is not triggered. Classification: `continuation-not-triggered`.

The B/mild trajectory exposes coordinate-order bias: proposal continues to rise after the 30.539 px state while oracle error worsens. A post-hoc design probe finds an independent `corner 2 / x +1 px` sibling that improves proposal to `0.266832` and oracle error to about `29.778 px` while remaining qualified, still without HMAC. That evidence motivates Build55.
