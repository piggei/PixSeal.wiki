# Build51 Local Proposal Surface

Build51 is a **completed research checkpoint**. **At this research checkpoint, Build44 was the latest qualified milestone.** Production Build43/42 behavior is unchanged.

## Evidence entering Build51

The qualification-host Build50 run included the B/mild 34.049 px `top+left` / pair-rank-3 / seed-rank-3 basin exactly as predicted by Build49. The unchanged proposal-only refinement moved the nearest result away to **43.168 px**, while held-out-qualified candidates increased from 7 to 11 and no candidate authenticated. B/angle stayed near 5.45 kpx from the oracle and remained informational.

Build51 therefore instrumented the existing optimizer rather than changing it.

## Method

For every top4-per-pair seed Build51 recorded every actually evaluated +/- move of the existing Build41 coordinate descent and sampled a deterministic proposal-only local stencil around the untouched seed. All trace/stencil geometry was frozen before held-out annotation. Secret key/HMAC and the SIFT/reference oracle remained downstream and could not steer geometry.

## Qualification-host result

The primary B/mild target is candidate 10 (`top+left`, side-pair rank 3, seed rank 3).

| quantity | result |
|---|---:|
| seed mean oracle error | 34.049 px |
| standard coarse-to-fine final error | 43.168 px |
| accepted moves | 9 |
| accepted moves improving oracle | 2 |
| accepted moves worsening oracle | 7 |
| best oracle state seen in exact trace | 25.172 px, rejected |
| better-both stencil point | `corner-2-x +2` |
| stencil proposal delta | +0.006966 (`0.201986 -> 0.208953`) |
| stencil oracle delta | -1.607 px (`34.049 -> 32.442`) |
| classification | `optimizer-opportunity` |

The 25.172 px trace state is **not** evidence that the refiner should have accepted it: it is `corner-2-x +16`, and proposal falls from `0.201986` to `0.076256`, so rejection is correct under the frozen blind objective.

The actionable point is `corner-2-x +2`: it improves both proposal and independent post-hoc geometry. The standard `16, 8, 4, 2, 1` schedule does not evaluate that `+2 px` move from the untouched seed because accepted coarse moves have already changed the state by the time the 2 px stage is reached. The useful direction is therefore not missing from the coordinate set; it is hidden by greedy schedule/state dependence.

For B/angle, candidate 18 starts at 5448.391 px, the accepted path ends at 5453.906 px, all five accepted moves worsen oracle error, and the stencil has no better-both point. Its classification remains `proposal-surface-misaligned`; it is an informational false-basin control rather than a tuning target.

## Decision

Build51 closes as **optimizer opportunity for B/mild**. The next experiment must test optimizer scheduling/state retention under the same proposal score before designing a new public observable. This directly motivates [[Build52 Fine Restart Optimizer|Build52-Fine-Restart-Optimizer]].

## Commands

```bash
make v4-build51-phone-surface-test
make v4-build51-phone-surface-diagnostic
```

Private outputs remain under `v4-phone private/build51-diagnostics/` and are never shipped.
