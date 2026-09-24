# Build55 — Continuation Sibling Stencil

Build55 is a **research-only optimizer diagnostic**. At this research checkpoint, Build44 was the latest qualified production milestone. No production path changes.

## Evidence entering Build55

The qualified Go 1.26.0 Build54 host run closes B/mild as `continuation-qualified-gain`. Candidate 10 retains 34 continuation states and reaches a held-out-qualified intermediate at **30.539 px** mean corner error, 1.908 px better than its pair-rank-1 parent. HMAC remains false. The B/angle target remains `continuation-not-triggered`.

The Build54 trajectory also exposes coordinate-order bias. Its 1 px continuation is Gauss-Seidel: once a coordinate improves proposal, that update is accepted immediately and later coordinates are evaluated from the modified state. A deterministic post-hoc design probe around the frozen 30.539 px state finds an independent `corner 2 / x +1 px` sibling that improves proposal from `0.257772` to `0.266832`, improves oracle error from `30.539` to about `29.778 px`, and remains qualified. The sibling still does not authenticate.

## Build55 question

Does evaluating every one-step coordinate neighbor **from the same frozen continuation parent**, rather than inheriting earlier coordinate updates, expose additional proposal-improving qualified geometry or HMAC recovery?

## Blind procedure

Build55 reproduces Build54 exactly through the retained continuation bank. Then, for every retained continuation state:

1. freeze that continuation state as the parent;
2. evaluate all eight corner coordinates in both `-1 px` and `+1 px` directions;
3. start each of the 16 evaluations from the exact same parent geometry;
4. retain every sibling whose unchanged proposal score improves by more than `1e-7`;
5. never rank or prune siblings using held-out validation, full-pilot detection, payload, ECC, HMAC or oracle geometry;
6. freeze the complete continuation+sibling bank;
7. only then annotate held-out/full-pilot qualification and run diagnostic single-candidate HMAC;
8. generate SIFT/reference oracle geometry only after both blind JSON outputs are complete.

The sibling stencil is bounded at 16 proposal evaluations per continuation parent. Build54 itself remains unchanged and reproducible.

## Commands

```bash
make v4-build55-phone-sibling-stencil-test
make v4-build55-phone-sibling-stencil-diagnostic
```

CLI:

```bash
pixseal v4-diagnose-phone-sibling-stencil \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

Private outputs are written under `v4-phone private/build55-diagnostics/`:

- `blind/phone-b-mild-sibling-stencil.json`
- `blind/phone-b-angle-sibling-stencil.json`
- `oracle/phone-b-mild-quad.json`
- `oracle/phone-b-angle-quad.json`
- `build55-sibling-parents.tsv`
- `build55-sibling-states.tsv`
- `build55-sibling-summary.tsv`
- `build55-sibling-stencil.md`

## Interpretation

For the primary B/mild target:

- `sibling-recovery`: at least one frozen sibling authenticates;
- `sibling-qualified-gain`: no HMAC, but at least one sibling improves proposal and post-hoc oracle error relative to its exact parent and passes unchanged qualification;
- `sibling-geometric-gain`: proposal and oracle improve, but the sibling does not qualify;
- `sibling-proposal-only`: proposal-improving siblings exist but none improve independent geometry;
- `sibling-not-triggered`: the target has no continuation parent with proposal-improving siblings.

Only HMAC-authenticated blind recovery can justify a later production candidate. Non-HMAC outcomes remain research evidence.

## Frozen invariants

Build55 does not change the encoder, Format-v4 wire format, public pilot, strength 48, ECC/Hamming/list decoder, whitening/HMAC domains, proposal score, qualification thresholds, production candidate depth/quorum, Build37 scanner path or deterministic Build44 JPEG/toolchain baseline.


## Qualified host result — 2026-09-24

The Go 1.26.0 host diagnostic confirms the order-bias hypothesis. For B/mild target candidate 10, Build55 freezes 91 proposal-improving siblings. The best qualified sibling is the independent `corner 2 / x +1 px` move from continuation state 7: proposal improves `0.257772 -> 0.266832`, post-hoc oracle error improves `30.539 -> 29.778 px`, and HMAC remains false. Classification: `sibling-qualified-gain`.

The B/angle target remains `sibling-not-triggered`. Across the complete blind banks, B/mild freezes 93 sibling states (76 qualified, 0 authenticated) and B/angle freezes 106 (0 qualified, 0 authenticated). No Build55 result is promoted to production.
