# Build58 — Second-Pair Continuation Sibling Stencil

Build58 is a **research-only optimizer diagnostic**. At this research checkpoint, Build44 was the latest qualified production milestone. No production path changes.

## Evidence entering Build58

The qualified-host Build57 artifact closes B/mild as `second-pair-continuation-qualified-gain`:

- target candidate 10 retains 65 second-pair parents and 154 continuation states;
- 147 target continuation states qualify and none authenticate;
- the best qualified intermediate reaches **26.968 px** post-hoc oracle error, `-7.080 px` from the original 34.049 px seed;
- later proposal-improving coordinates on the same branch move away from that geometric minimum;
- B/angle target candidate 18 remains not triggered and its complete continuation bank has no qualified state.

Build58 does **not** select the 26.968 px state. Every retained Build57 continuation state is treated identically.

## Blind procedure

For every frozen Build57 post-second-pair continuation state:

1. keep the exact parent geometry and proposal score;
2. evaluate all 8 corner coordinates at both `-1 px` and `+1 px`;
3. start every one of the 16 evaluations from the identical parent, so no sibling inherits a previous coordinate update;
4. retain every sibling that improves the unchanged proposal by more than `1e-7`;
5. do not use held-out qualification, payload, ECC, HMAC or oracle information to create or retain siblings;
6. freeze the complete B/mild+B/angle sibling bank;
7. only then apply unchanged qualification and diagnostic HMAC;
8. generate SIFT/reference oracle geometry only after both blind outputs are complete.

The added Build58 search is bounded to 16 sibling evaluations per retained Build57 continuation state.

## Commands

```bash
make v4-build58-phone-second-pair-sibling-stencil-test
make v4-build58-phone-second-pair-sibling-stencil-diagnostic
```

CLI:

```bash
pixseal v4-diagnose-phone-second-pair-sibling \
  -in phone-b-mild.jpg \
  -key "PixSeal-v4-TestKey-2026" \
  -width 1632 -height 1632 -json
```

Private outputs are written below `v4-phone private/build58-diagnostics/`.

## Interpretation

- `second-pair-sibling-recovery`: at least one frozen sibling authenticates;
- `second-pair-sibling-qualified-gain`: no HMAC, but at least one frozen sibling improves proposal and post-hoc oracle error relative to its exact Build57 parent and passes unchanged qualification;
- `second-pair-sibling-geometric-gain`: proposal and oracle improve but the sibling does not qualify;
- `second-pair-sibling-proposal-only`: proposal-improving siblings exist but none improve independent geometry;
- `second-pair-sibling-not-triggered`: no retained Build57 continuation state emits a proposal-improving sibling.

Only HMAC-authenticated blind recovery can justify a later production candidate.

## Frozen invariants

Build58 does not change encoder, Format-v4 wire format, public pilot, strength 48, ECC/Hamming/list decoder, whitening/HMAC domains, proposal score, qualification thresholds, production candidate depth/quorum, Build37 scanner path or deterministic Build44 JPEG/toolchain baseline.

## Qualified host result — 2026-09-24

Build58 closes as `second-pair-sibling-qualified-gain` on the Go 1.26.0 host. B/mild freezes 275 sibling states, 271 qualified and 0 authenticated. Target candidate 10 improves from its exact 26.968 px parent to a qualified sibling at 26.149 px while proposal rises from 0.276536 to 0.285435. B/angle freezes 542 siblings, 0 qualified and 0 authenticated. This result motivates Build59; Build44 remains the production baseline.
