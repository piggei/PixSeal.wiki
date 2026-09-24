# Format-v4 Build47 — frozen candidate bank observability

Build47 is a research-only diagnostic checkpoint. **At this research checkpoint, Build44 was the latest qualified production milestone.** Build43 production behavior is unchanged: it still keeps the same two side pairs and freezes at most 32 candidates before held-out qualification.

## Evidence entering Build47

Build46 showed that the single held-out-qualified candidates for both B/mild and B/angle fail a diagnostic singleton decode. Post-hoc oracle distance measured about 62.7 px mean error for B/mild and about 5585 px for B/angle. The existing ensemble and Build42 bank quorums therefore remain frozen.

## Question

Build47 asks whether a substantially better geometry is excluded by Build43 proposal breadth: first by cell-depth pruning within the same two selected side pairs, then by side-pair ranking. It does not assume that the numeric 32-candidate cap alone is the limiting factor.

## Diagnostic bank

The Build47 laboratory path uses three explicit proposal-only tiers. **32 / production** is exactly the Build43 proposal structure: the top two side pairs and cell ranks 0 and 3, even if fewer than 32 valid candidates are produced. **64 / selected-pair-depth** adds cell ranks 1 and 2 on those same selected pairs. **128 / all-pair-extension** additionally explores side-pair ranks 3 through 6 using cell ranks 0 and 3. These are theoretical ceilings, so `available` may be lower. This does **not** change `experimentalV4PhoneBuild43MaxFrozen`, which remains 32 in production.

For every frozen candidate Build47 records proposal, held-out validation, full pilot score/margin/origin, qualification result, source side pair/rank, and source/working quadrilateral. Single-candidate HMAC is attempted only for candidates that already pass the unchanged Build43 qualification gates.

## Oracle discipline

Both blind JSON files are completed before SIFT/reference registration is run. Oracle geometry is then used only post-hoc to measure candidate distance. It cannot create, rank, refine or qualify a blind candidate.

## Private study

```bash
make v4-build47-phone-frozen-bank-test
make v4-build47-phone-frozen-bank-diagnostic
```

The private output is written under `v4-phone private/build47-diagnostics/` and must never be packaged.

Interpretation:

- if the oracle-nearest error drops sharply between 32 and 64/128, candidate pruning is implicated;
- if no candidate approaches the oracle even at 128, proposal generation/basin coverage is the next research target;
- B/mild remains primary; B/angle remains informational.

## Diagnostic revision after the first physical run

The first Build47 checkpoint raised the nominal frozen cap to 128 but still reused the Build43 traversal shape: two selected side pairs, two cell ranks per pair and at most eight candidates per basin. That structure can emit at most 32 candidates, which explains the first physical `32/32/32` result for B/mild and `28/28/28` for B/angle. Those measurements remain valid for the production-tier bank, but they did not test additional proposal breadth.

The corrected Build47 snapshot preserves that exact production tier and then adds the `selected-pair-depth` and `all-pair-extension` tiers. Production Build43/Build44 behavior is unchanged.

## Qualification-host result

On B/mild, the production and selected-pair-depth tiers have the same oracle-nearest mean error, 59.734 px. The all-pair extension finds a closer 34.049 px candidate from `top+left`, side-pair rank 3, cell rank 0; it is not held-out qualified. Qualified-candidate count rises to 12 in the all-pair bank, so simply promoting all six pairs is not justified. B/angle changes only from 5499.824 px to 5448.391 px and remains informational. This result motivates Build48 local refinement rather than broader acceptance.
