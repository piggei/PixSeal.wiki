# Build62 — Fourth-Pair Escape from Proposal-Local Build61 Siblings

Research-only. At this research checkpoint, Build44 was the latest qualified production milestone. Build62 changes no production encoder/decoder path, proposal score, threshold, quorum, pilot, ECC/Hamming, whitening or HMAC domain.

## Evidence entering Build62

The qualified Go 1.26.0 Build61 artifact closes B/mild as `third-pair-sibling-qualified-gain`: 593 siblings are frozen, 591 qualify, none authenticate, and the best qualified sibling reaches **24.614 px**. Its exact parent is **25.359 px**, a **-0.745 px** local oracle gain while proposal rises to `0.288064`. B/angle freezes 1902 siblings with 0 qualified and 0 authenticated.

## Blind rule

For every frozen Build61 third-pair sibling, Build62 evaluates all 16 independent +/-1 px one-coordinate neighbors using proposal only. A parent is `coordinate_local` only when none improves proposal. Only then does Build62 evaluate the bounded 112-combination coupled two-coordinate +/-1 px stencil, retaining at most eight proposal-improving states ordered only by proposal. The entire B/mild+B/angle fourth-pair bank is frozen before qualification or HMAC; SIFT/reference geometry is generated only afterwards.

## Commands

```sh
make v4-build62-phone-fourth-pair-escape-test
make v4-build62-phone-fourth-pair-escape-diagnostic
```

Outputs live under `v4-phone private/build62-diagnostics/` and include blind JSON, post-hoc oracle quads, parent/state TSVs, a summary TSV and Markdown report.

## Post-hoc labels

- `fourth-pair-recovery`: at least one fourth-pair state authenticates by HMAC;
- `fourth-pair-qualified-gain`: proposal and oracle both improve relative to the exact Build61 sibling parent and unchanged qualification passes;
- `fourth-pair-geometric-gain`: proposal and oracle improve but qualification does not pass;
- `fourth-pair-proposal-only`: pair states exist but no oracle gain is observed;
- `fourth-pair-not-triggered`: no retained fourth-pair state on the target.

Whole-bank B/angle qualification/HMAC counts remain explicit because Build60 previously exposed rare unauthenticated qualification leakage under larger banks.


## Qualified-host result

Build62 closes B/mild as `fourth-pair-qualified-gain`: 492 fourth-pair states are frozen, 491 qualify and none authenticate. The best qualified target state reaches **24.056 px** from its exact **25.641 px** parent (`-1.585 px`). B/angle target remains not triggered; the full B/angle bank contains **3746** fourth-pair states, **0 qualified**, **0 authenticated**.
