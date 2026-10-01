## Current — Build75 ordered-parallel Build47 basin candidate over qualified Build73

Build73 remains the **current qualified smartphone baseline** after two independent retained Go 1.26.0 gates passed exact 9/9 semantic equivalence and reproduced the ordered generation-three scheduling gain.

Build74 has now completed the freeze decomposition with a retained 9/9 PASS. Basin generation accounts for ~77–79% of Build47 freeze in every deep case, across exactly 16 independent tasks: 4 production, 4 depth and 8 all-pairs. Pair scoring is the next serial cost; cells and plane preparation are small.

**Build75** therefore changes only physical basin scheduling:

- preserve Build73 recovery unchanged;
- preserve exact Build47 pair ranking, cells, tier order and proposal count;
- freeze all basin inputs in historical traversal order;
- execute independent basin calls with one bounded pool;
- store by task index and commit strictly in original order;
- promote only after exact semantic equivalence and reproducible physical speedup.

See [[Build73 Ordered Generation-Three Parallel|Build73-Ordered-Generation3-Parallel]], [[Build74 Build47 Freeze Profiling|Build74-Build47-Freeze-Profiling]] and [[Build75 Ordered-Parallel Build47 Basins|Build75-Ordered-Basin-Parallel]].

## Build76 current experiment

Build75 is frozen as the qualified baseline. Build76 tests ordered global parallelism for generation two only. Promotion requires exact semantic equivalence plus a reproducible performance improvement on two retained Go 1.26.0 physical runs.
