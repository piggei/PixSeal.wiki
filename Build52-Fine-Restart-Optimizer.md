# Build52 Fine Restart Optimizer

Build55 was the active research snapshot at that checkpoint. **At this research checkpoint, Build44 was the latest qualified milestone.** It changes no production decoder behavior.

## Why Build52 exists

Build51 found a concrete B/mild state that the existing score prefers and the independent oracle also considers geometrically better: from the untouched 34.049 px target seed, `corner-2-x +2` changes proposal `0.201986 -> 0.208953` and post-hoc oracle error `34.049 -> 32.442 px`.

The ordinary Build41 coordinate descent is greedy and scheduled `16, 8, 4, 2, 1`. Earlier accepted coarse moves alter the current state before the 2 px stage, so the useful `+2 px` move is never tested from the untouched seed. Build52 asks whether a small independent fine restart can preserve that local opportunity without changing the score or using oracle information.

## Blind experiment

For every unchanged Build50/51 top4-per-side-pair seed, Build52 creates two paths:

1. the unchanged Build41 coarse-to-fine endpoint;
2. an independent proposal-only restart from the untouched seed with fixed steps `2 px -> 1 px`.

The fine restart retains:

- the untouched seed;
- every accepted proposal-improving intermediate state;
- the final fine endpoint.

This is deliberately bounded. It is not a general beam search and does not expand the side-pair or seed bank.

## Leakage barrier

The ordering is strict:

1. generate the same blind top4 seeds as Builds50/51;
2. generate the unchanged coarse endpoint and all fine-restart states from proposal evidence only;
3. freeze the complete state bank;
4. annotate held-out/full-pilot qualification;
5. run diagnostic HMAC only after qualification;
6. only after both B/mild and B/angle blind JSON files exist, generate SIFT/reference geometry and compute oracle error.

Secret key, payload, ECC outcome, HMAC and oracle geometry cannot generate, rank, move or select geometry.

## Commands

Public/source regression:

```bash
make v4-build52-phone-optimizer-test
```

Private qualification-host study:

```bash
make v4-build52-phone-optimizer-diagnostic
```

Private output belongs under `v4-phone private/build52-diagnostics/` and is never shipped.

## Decision rule

B/mild is primary; B/angle is informational.

- `optimizer-recovery`: a retained fine state survives public qualification and authenticates;
- `optimizer-partial-gain`: a fine state improves both proposal and post-hoc oracle versus the untouched seed but does not authenticate;
- `optimizer-no-gain`: the bounded restart does not preserve a useful better-both state.

No outcome automatically changes production. Any candidate production modification must be separately designed and then re-pass the complete unchanged Build44 physical gate, including all three control rejections and the four currently qualified marked passes.


## Qualified host result — 2026-09-24

The Go 1.26.0 qualification host completed both Build52 targets.

| image / target | seed oracle | coarse baseline | fine best | best qualified fine | HMAC | classification |
|---|---:|---:|---:|---:|---|---|
| B/mild c10 | 34.049 px | 43.168 px | 31.747 px | 32.442 px | no | `optimizer-partial-gain` |
| B/angle c18 | 5448.391 px | 5453.906 px | 5448.391 px | n/a | no | `optimizer-no-gain` |

B/mild confirms that scheduling/state retention matters, but the `2 -> 1 px` greedy restart is not enough for recovery. The qualified 32.442 px state is preserved, while the next proposal-improving 2 px state reaches 31.747 px but loses qualification. This motivates [[Build53 Coupled Pair Escape|Build53-Coupled-Pair-Escape]] rather than a score or threshold change.
