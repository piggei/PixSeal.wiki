# Build78 — Continuation4 Internal Profiling

Build78 is **observability-only** over the qualified Build76 smartphone baseline. It keeps the exact Build76 bank/order and scheduling and instruments only the existing Build55 continuation4 loop. Timing from Build78 is diagnostic and cannot be used to promote the build.

## Evidence from Build77

The retained Build77 physical matrix passed 9/9 exact semantic equivalence. Generation four already scales almost ideally across eight workers:

```text
B/mild: 20,868 ms wall / 165,708 ms worker ~= 7.94x
B/angle: 121,551 ms wall / 971,006 ms worker ~= 7.99x
```

The internal worker-time split was:

```text
B/mild: single4 39,065 ms; pair4 62,994 ms; continuation4 63,643 ms
B/angle: single4 126,386 ms; pair4 355,904 ms; continuation4 488,696 ms
```

Continuation4 is therefore the largest measured gen4 component on B/angle. Build78 asks what that work consists of rather than moving another parallel barrier.

## Measurements

For every continuation4 call Build78 records:

- call/input count;
- +/- coordinate probe attempts;
- movement-limit rejects;
- homography-construction rejects;
- actual fold-score evaluations;
- invalid scores;
- valid non-improving probes;
- proposal-improving probes;
- accepted continuation states;
- duplicate accepted quads (diagnostic only);
- coordinate-descent pass count;
- cumulative continuation worker time;
- cumulative time inside `experimentalV4PhoneBuild41FoldScore`;
- residual preparation/control-flow worker time;
- min/median/max call time, evaluation count and accepted-state count.

The dominant continuation call is selected deterministically by evaluation count with original traversal order as tie-break. Timing, oracle/reference geometry, secret data and HMAC cannot select it.

## Frozen semantics

Build78 preserves:

- Build75 ordered-parallel freeze;
- Build76 prefix1 + ordered gen2 pool;
- Build73 ordered gen3 pool;
- Build71 ordered gen4 scheduling;
- the exact Build55 coordinate-descent decision rule;
- Build68 qualification-plane reuse;
- Build66 ordered protected-data decode and first-logical-HMAC semantics.

## Regression contract

The local regression requires both:

1. profiled continuation output equals `experimentalV4PhoneBuild55Continue` state-for-state and evaluation-for-evaluation;
2. complete Build78 blind bank equals Build76 in evaluation count, size, order, quad, homography, proposal and validation values.

## Commands

```bash
make clean
make v4-build78-phone-continuation4-profile-test
make v4-build78-phone-physical-test
```

Diagnostics:

```text
v4-phone private/build78-diagnostics/build78-phone-continuation4-profile.tsv
v4-phone private/build78-diagnostics/build78-phone-continuation4-profile.md
```

The diagnostics are staged and published atomically only after a full 9/9 PASS.

## Retained physical result

The qualified Go 1.26.0 host passed the complete 9/9 semantic-equivalence matrix. `B/mild` remains `79259 / 937 / 935 / 691 / 2120047` with HMAC/payload PASS; `B/angle` remains `334857 / 6198 / 0` and REJECT. Controls and historical positive paths are unchanged.

Continuation4 cost is overwhelmingly FoldScore work:

```text
B/mild: continuation worker 67,832 ms; FoldScore 67,777 ms = 99.92%
B/angle: continuation worker 500,652 ms; FoldScore 500,211 ms = 99.91%
```

B/mild performed 16,496 FoldScore evaluations, 15,557 of them valid non-improving probes (94.31%). B/angle performed 118,004 FoldScore evaluations after 476 movement-limit rejects, with 111,801 valid non-improving probes (94.74%). Neither case reported homography rejects, invalid scores or duplicate accepted states. The next measurement target is therefore the FoldScore kernel, not continuation bookkeeping. See [Build79 FoldScore Kernel Profiling](Build79-FoldScore-Kernel-Profiling).
