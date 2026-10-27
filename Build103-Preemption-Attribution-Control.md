# Build103 — preemption-attribution control

Completed semantic/observability PASS, 2026-10-27; protocol fixed before retained results. Diagnostic study only; qualified Build98 / previous Build93 and Build100 non-promotion unchanged.

Build102 observed a 5.39–7.66% asyncPreempt sample share without establishing removable cost. Build103 compares explicit default behavior with diagnostic `GODEBUG=asyncpreemptoff=1` in fresh processes running the same binary and identical, privately saved Gen4 snapshots. Every field and float bit, raster, task order, bank and non-timing telemetry must remain exact.

Each retained B/mild and B/angle case receives eight unprofiled D O O D | O D D O replays, followed by two separate CPU-profile processes. Require all 20 exact replays, all four profiles and stable source/corpus hashes for closure. Keep profile rows out of timing means. Fix eight workers, GOGC=100 and GOMEMLIMIT=off; replace inherited GODEBUG per child. Timeouts are enforced externally and interrupted child process groups are cleaned up.

Predeclared attribution rule: support a material diagnostic effect only if diagnostic-off improves mean pool wall and live total CPU by at least 5% on **both** cases and **every** paired wall/CPU comparison is favorable. Otherwise attribution is mixed/unsupported. Vanishing samples alone prove neither speedup nor pure artifact. The flag also affects GC/stack handling; no production setting recommendation, physical qualification, historical guard revision or promotion follows.

Source gate: `make v4-build103-preemption-test`. Private retained study: `make v4-build103-preemption-profile`. Detailed protocol: [repository document](https://github.com/piggei/PixSeal/blob/main/docs/V4_BUILD103_PREEMPTION_ATTRIBUTION_CONTROL.md).

Both qualified references and all **20 exact complete-bank replays** passed, with stable source/corpus/snapshot checksums and four separate profiles. Source/exactness/race/CLI/vet, serialization/mutation, fresh-process smoke and structural/frozen-core/pilot gates passed. The infrastructure-interrupted preparation is preserved separately and excluded entirely; the same protocol was restarted after restoration. The final two angle CPU profiles were collected after a later external interruption; original timing rows are unchanged and all profiles remain excluded from timing means.

| case | default pool ms | diagnostic pool ms | change | default live CPU ms | diagnostic live CPU ms | change |
|---|---:|---:|---:|---:|---:|---:|
| B/mild | 20,647.250 | 19,727.250 | -4.46% | 158,260.000 | 151,330.000 | -4.38% |
| B/angle | 127,833.250 | 124,495.750 | -2.61% | 990,280.000 | 964,655.000 | -2.59% |


All eight paired comparisons and both case conjunctions are retained. Predeclared material-effect rule: **MIXED/UNSUPPORTED**. This does not establish a production speedup or uniquely explain a historical slowdown. The six public numeric tables are linked from the repository document; raw raster-bearing snapshots, logs, binary and profiles remain private. Future kernel work should begin with exact public tests/benchmarks and retain contemporaneous identical-work controls.

A post-study test-only fix makes the public subprocess smoke test independent of the caller CPU limit; GOMAXPROCS=1 source tests pass. The archive distinguishes original measured sources/binary from the final test-source manifest; measured kernels and results are unchanged.
