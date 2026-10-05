## Active: Build81

Build76 remains the qualified smartphone baseline. Build80 is closed as a **rejected performance candidate**: its physical run preserved exact geometry and protected-data semantics but regressed the full matrix to 806,849 ms (+6.4%), with B/angle geometry +14.9%.

Build81 removes the Build80 spatial cache completely. It replaces only `.299*r`, `.587*g` and `.114*b` in continuation4 FoldScore sampling with three exact 256-entry `float64` product tables. There is no bounding-box pre-pass, no scratch luminance rectangle and no fallback. Promotion requires the exact Build76 matrix plus a material speedup in two independent Go 1.26.0 physical runs.

See [[Build80 Exact Local Luminance Cache|Build80-Exact-Local-Luminance-Cache]] and [[Build81 Exact Luminance LUT|Build81-Exact-Luminance-LUT]].

## Current — Build75 ordered-parallel Build47 basin candidate over qualified Build73

Build76 remains the **current qualified smartphone baseline** after two independent retained Go 1.26.0 gates passed exact 9/9 semantic equivalence and reproduced the ordered generation-two scheduling gain.

Build74 has now completed the freeze decomposition with a retained 9/9 PASS. Basin generation accounts for ~77–79% of Build47 freeze in every deep case, across exactly 16 independent tasks: 4 production, 4 depth and 8 all-pairs. Pair scoring is the next serial cost; cells and plane preparation are small.

**Build75** therefore changes only physical basin scheduling:

- preserve Build73 recovery unchanged;
- preserve exact Build47 pair ranking, cells, tier order and proposal count;
- freeze all basin inputs in historical traversal order;
- execute independent basin calls with one bounded pool;
- store by task index and commit strictly in original order;
- promote only after exact semantic equivalence and reproducible physical speedup.

See [[Build73 Ordered Generation-Three Parallel|Build73-Ordered-Generation3-Parallel]], [[Build74 Build47 Freeze Profiling|Build74-Build47-Freeze-Profiling]] and [[Build75 Ordered-Parallel Build47 Basins|Build75-Ordered-Basin-Parallel]].

## Build76 qualified result

Build76 passed two independent retained Go 1.26.0 physical gates with exact semantics and is the current qualified smartphone baseline. Later builds 77–79 are observability-only unless explicitly promoted by a separate reproducible qualification gate.
