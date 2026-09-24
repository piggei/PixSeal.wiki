# Build49 Proposal Ranking Observability

Build49 is a completed diagnostic checkpoint. **At that checkpoint, Build44 was the latest qualified milestone; Build55 was the active research snapshot at that checkpoint.** Production Build43/42 behavior is unchanged.

## Evidence entering Build49

The qualification-host Build48 run selected 12 seeds per image. For `B/mild`, held-out-qualified candidates increased from 4 before refinement to 7 after refinement, but **0 authenticated**. The oracle-nearest selected seed improved only from **46.202 px** to **44.436 px** mean corner error. Build47 had already exposed a better **34.049 px** all-pair candidate (`top+left`, pair rank 3, cell rank 0), proving that Build48's top-2-per-pair proposal selection discarded the best known basin before refinement.

`B/angle` remained a distant false-basin case (~5.45 kpx oracle error) and stays informational.

## Method

Build49 changes no geometry. It freezes the corrected Build47 extended bank and records proposal-only observables for every candidate:

- raw proposal score;
- proposal fold 1 / fold 2, mean, minimum and disagreement;
- balanced-fold diagnostic;
- proposal-tile mean/stddev/min/max/positive fraction;
- tile-consistency diagnostic;
- side-pair robust score;
- cell mean / robust score;
- global and within-pair ranks.

The Build49 CLI accepts **no key**. All proposal ranks are fixed before held-out/full-pilot qualification is merely annotated. The private script writes both blind JSON files before creating any SIFT/reference oracle.

Afterward, post-hoc analysis reports:

- oracle-nearest candidate and its ranks under each observable;
- proposal `top 2 / 4 / 6 / 8 per pair` coverage;
- Spearman correlation between each proposal-only observable and negative oracle error.

These correlations are descriptive evidence only; they cannot retroactively alter blind ranking.

## Commands

```bash
make v4-build49-phone-proposal-ranking-test
make v4-build49-phone-proposal-ranking-diagnostic
```

Private output belongs under `v4-phone private/build49-diagnostics/` and is never packaged.

## Decision gate

If the B/mild oracle-nearest candidate enters at proposal top 4/6/8, seed-depth pruning is plausible. If another proposal-only observable ranks it materially better than raw proposal, that observable can be tested prospectively in a later build against controls and all qualified PASS cases. If no measured public observable improves ranking, the next experiment must change the geometric observable rather than simply widen search/refinement.


## Qualification-host result — 2026-09-23

For `B/mild`, the oracle-nearest candidate is index 67 at **34.049 px** mean corner error, from `top+left`, side-pair rank 3, all-pair-extension, cell rank 0. It is raw-proposal rank 17 globally but **rank 3 within its side pair**. The same candidate is fold-min rank 7, balanced-fold rank 12 and tile-consistency rank 13 within the pair. Thus none of the measured alternative observables improves on the unchanged raw proposal score for retaining the best known basin.

For `B/angle`, the oracle-nearest candidate remains **5448.391 px** from the reference (`top+bottom`, pair rank 5, all-pair-extension, cell rank 0), despite raw-proposal rank 3 within its pair. It remains informational.

The justified next experiment is Build50: retain blind top4 seeds per side pair under the existing proposal score and apply the same proposal-only local refinement as Build48.
