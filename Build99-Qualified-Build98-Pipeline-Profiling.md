# Build99 — profile unchanged qualified Build98

**Completed observability-only PASS on 2026-10-23. Current qualified baseline Build98, previous Build93.**

The Go 1.26.0 source gate, low-overhead timing pass and both later CPU-profile passes passed with exact inherited and Gen3 telemetry. B/mild authenticates; B/angle rejects. No recovery algorithm changed and this is not a new nine-photo qualification.

| case | deep total | geometry | freeze | Gen3 | Gen4 | qualification | decode |
|---|---:|---:|---:|---:|---:|---:|---:|
| B/mild | 83,618 ms | 60,628 ms | 22,567 ms | 10,609 ms | 18,907 ms | 12,678 ms | 10,098 ms |
| B/angle | 187,601 ms | 185,870 ms | 21,276 ms | 36,337 ms | 113,604 ms | 1,479 ms | 0 ms |

Gen4 remains 60.56% of B/angle deep wall. A bounded structural target exists before the parallel search: six public side-pair scores are still calculated serially, costing 12.29 / 10.27 sampled CPU-s. The next proposed Build100 candidate computes those fixed tasks in a bounded pool, commits in original pair order, then keeps stable ranking and all downstream work unchanged. No speedup or promotion is claimed before exactness, race, complete-freeze benchmark, retained comparison and physical qualification.

CPU seconds are cumulative and overlap through call chains; they are not wall shares. Since the exact reader/continuation helper is shared across Gen3 and Gen4, reader attribution must be filtered to the Gen4 call chain. The source summary `docs/qualified-baselines/build99-profile-summary.tsv` does so. Raw artifacts remain private in `v4-phone private/build99-profile/` and `build99-profile.zip`.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build99-qualified-pipeline-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build99-qualified-pipeline-profile
```

Private artifacts are retained under `v4-phone private/build99-profile/`, including a symbolizable test binary, source/corpus hashes, metadata, stage timings and focused CPU reports. Existing output is refused and failed stages are preserved. Only non-sensitive summaries will enter source documentation.

At the Build99 checkpoint the profile selected only the next scheduling hypothesis. [Build100](Build100-Ordered-Parallel-Pair-Scoring) later implemented and evaluated it, then closed without promotion. Build95 and Build97 remain closed. This two-case profile is not a nine-photo promotion gate. See source `docs/V4_BUILD99_QUALIFIED_BUILD98_PIPELINE_PROFILE.md`, [Build98](Build98-Exact-Generation3-Fetch-Extension) and [Roadmap](Roadmap).
