# Build53 Coupled Pair Escape

Build53 is a completed **research checkpoint**. **At this research checkpoint, Build44 was the latest qualified milestone.** It changes no production decoder behavior.

## Why Build53 exists

The qualified Build52 host run confirms only a partial optimizer gain. B/mild candidate 10 starts at 34.049 px, the unchanged coarse baseline ends at 43.168 px, and the fine restart preserves a best-oracle state at 31.747 px plus a held-out-qualified state at 32.442 px. No state authenticates, so B/mild is `optimizer-partial-gain`. B/angle is `optimizer-no-gain`.

The qualified Go 1.26.0 host run confirms that mechanism. The B/mild target has one 1 px coordinate-local root at 32.442 px and four retained proposal-improving pair states; all four remain qualified. Pair rank 2 (`corner-1-y -1` + `corner-2-x +1`) reaches 31.842 px while improving proposal. No pair state authenticates, so B/mild is `pair-qualified-gain`. The B/angle target does not trigger pair scanning and is `pair-not-triggered`.

## Blind algorithm

For every unchanged top4-per-side-pair seed:

1. retain the untouched seed plus every accepted proposal-only 2 px intermediate as a root;
2. probe each root with all 16 individual +/-1 px coordinate moves;
3. if any individual move improves proposal, do not run pair escape at that root;
4. if none improves proposal, classify the root as `coordinate_local`;
5. evaluate all `C(8,2) x 4 = 112` coupled +/-1 px two-coordinate moves;
6. retain at most the top eight proposal-improving pair states, ranked only by proposal;
7. freeze the complete root/pair bank for every seed before qualification.

## Leakage barrier

Root generation, locality classification, pair triggering, pair generation and pair ranking use public/proposal evidence only. Held-out/full-pilot qualification is evaluated after the complete geometry bank is frozen. Diagnostic HMAC is attempted only on qualified frozen states. SIFT/reference geometry is generated only after both blind B/mild and B/angle JSON files exist and is post-hoc only.

Secret key, payload, ECC/Hamming, HMAC and reference/oracle evidence never create, trigger, move or rank geometry.

## Commands

```bash
make v4-build53-phone-pair-escape-test
make v4-build53-phone-pair-escape-diagnostic
```

Private output belongs under `v4-phone private/build53-diagnostics/` and is never shipped.

## Interpretation

Post-hoc labels are:

- `pair-recovery`: at least one retained pair state authenticates;
- `pair-qualified-gain`: proposal and oracle improve relative to the triggering root and the pair state passes unchanged qualification, but no HMAC succeeds;
- `pair-geometric-gain`: proposal and oracle improve but qualification fails;
- `pair-no-proposal-escape`: a coordinate-local target root has no proposal-improving coupled move;
- `pair-no-oracle-gain`: coupled proposal improvements do not improve independent oracle error;
- `pair-not-triggered`: the target candidate has no 1 px coordinate-local 2 px root.

No Build53 label changes production. Even a recovery would require a separate production candidate and the complete unchanged Build44 physical gate.


## Qualified host result

Build53 is closed as `pair-qualified-gain` for B/mild and `pair-not-triggered` for the B/angle target. No Build53 state authenticates, so no production promotion is justified. The next research step is [Build54 Post-Pair Continuation](Build54-Post-Pair-Continuation).
