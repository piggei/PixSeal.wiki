# Build59 — Third Pair Escape

Build59 is a completed research-only host study. At this research checkpoint, Build44 was the latest qualified production milestone.

The qualified Build58 host artifact closes B/mild as `second-pair-sibling-qualified-gain`: the complete B/mild bank contains 275 sibling states, 271 qualified and 0 authenticated. Target candidate 10 improves from its exact Build57 parent at 26.968 px to a qualified Build58 sibling at 26.149 px while proposal rises from 0.276536 to 0.285435. B/angle contains 542 sibling states, 0 qualified and 0 authenticated.

Build59 does not oracle-select the 26.149 px state. It reproduces every frozen Build58 sibling, probes all 16 independent one-coordinate +/-1 px neighbors using the unchanged proposal score, and only for proposal-local siblings evaluates the bounded 112 coupled two-coordinate +/-1 px moves inherited from Build53. At most eight pair states are retained per local sibling, ordered only by proposal.

The complete B/mild+B/angle bank is frozen before held-out/full-pilot qualification, diagnostic HMAC or any oracle use. SIFT/reference geometry is generated only after both blind JSON outputs exist and is post-hoc only.

## Qualified-host result

On Go 1.26.0, B/mild freezes 180 third-pair states; 175 qualify and none authenticate. Target candidate 10 closes as `third-pair-qualified-gain`: the best qualified third-pair state reaches **25.407 px** post-hoc oracle error, **1.664 px** better than its exact **27.071 px** Build58 sibling parent while proposal also improves. B/angle target candidate 18 remains `third-pair-not-triggered`; the complete B/angle bank contains 914 third-pair states, 0 qualified and 0 authenticated.

The original Build59 artifact preserves the valid B/mild blind JSON; a later oracle-enabled rerun accidentally truncated that one JSON file after reports had already been produced. A reconciled artifact combines the original blind JSON with the later oracle/report files and matches all state and qualification counts.

Private qualification targets:

```bash
make v4-build59-phone-third-pair-escape-test
make v4-build59-phone-third-pair-escape-diagnostic
```

Post-hoc classifications are `third-pair-recovery`, `third-pair-qualified-gain`, `third-pair-geometric-gain`, `third-pair-proposal-only`, and `third-pair-not-triggered`. None changes production behavior.
