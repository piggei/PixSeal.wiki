# Format-v4 Build48 — proposal-only local projective refinement

Build48 is a completed research checkpoint. **At this research checkpoint, Build44 was the latest qualified production milestone.** Production Build43/42 behavior is unchanged.

## Evidence entering Build48

The corrected Build47 host run shows that B/mild's oracle-nearest mean corner error stays at 59.734 px when only deeper cells of the two production-selected side pairs are added. Extending to all six side pairs exposes a closer 34.049 px basin from `top+left`, side-pair rank 3, cell rank 0. That candidate is not held-out qualified. B/angle remains a distant false-basin case and stays informational.

## Method

1. Generate the corrected Build47 extended proposal bank.
2. Group candidates by side-pair rank.
3. Select at most two seeds per side pair using proposal score only.
4. Run bounded eight-coordinate local projective refinement using proposal folds only.
5. Freeze all refined geometries.
6. Evaluate before/after held-out validation and full-pilot score/margin/origin.
7. Attempt diagnostic HMAC only for post-qualified candidates.
8. After both blind JSON files are complete, generate the SIFT/reference oracle and measure before/after corner error.

The key, payload, ECC result, HMAC and oracle cannot steer geometry.

## Commands

```bash
make v4-build48-phone-local-refine-test
make v4-build48-phone-local-refine-diagnostic
```

Private results are written under `v4-phone private/build48-diagnostics/` and are not packaged.

## Decision gate

B/mild is primary. A meaningful drop from ~34 px toward a few pixels, particularly if the refined candidate then passes held-out/full-pilot qualification and authenticates, would justify a later bounded production experiment. If proposal improves but oracle error does not, the proposal observable rather than search breadth needs revision. B/angle alone cannot drive production changes.


## Qualification-host result

`B/mild`: 12 seeds, 4 pre-qualified, 7 post-qualified, 0 authenticated. Oracle-nearest selected seed moved from 46.202 px to 44.436 px. Because Build47 had already exposed a 34.049 px candidate that was not selected by Build48, the experiment rejects "stronger local refinement first" as the immediate next step and motivates Build49 proposal-ranking observability.

`B/angle`: 12 seeds, 1 pre-qualified, 1 post-qualified, 0 authenticated; oracle error remained ~5.45 kpx. It stays informational.
