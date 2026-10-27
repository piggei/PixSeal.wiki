# Build104 — exact fixed-block reader candidate

Closed exact / public benchmark criterion not met / NOT PROMOTED, 2026-10-27; protocol fixed before results. Qualified Build98 / previous Build93 and Build100 non-promotion remain unchanged. Build103 code/wiki have been published (4924c25 / 086df21).

The continuation reader remains expensive in Build103 profiles. Build104 makes its existing 8×8 contract explicit with constant loops and safe Go slice-to-array views of the existing cosine rows. Sampling, floating operations/order, RGB access, homography, geometry decisions and protected decode are unchanged. Candidate code is test-only and has no normal-command wiring. This is different from the earlier rejected scalar DCT-load hoist and direct-RGB-load experiments.

A semantic-coverage search, before timings, selected a public seeded-noise fixture that really enters continuation: 256 evaluations, 128 continuation FoldScores, 16,384 block reads and six ordered Gen4 output candidates. The old Build97 synthetic root exercises probes but not continuation and is unsuitable for this candidate. Exact bit/state/bank/counter, structural, race, CLI/vet and frozen-core/pilot gates passed.

The predeclared benchmark uses one binary, fresh children, default preemption and eight workers. Two balanced sessions cover three reader geometries, complete Generation4 and an eight-task pool. Each metric uses Q C C Q | Q Q | C Q Q C: four candidate pairs plus an identical-qualified control. All 100 slots are retained. To authorize a later retained comparison, both stage metrics must improve at least 3% in **each** session, all their pairs must be favorable, reader means must not regress, and the fixed allocation gates must pass (exact reader/stage bytes/counts; pool count exact and bytes within1%). Controls describe variation and never relax the speed criterion. The complete benchmark fails that unchanged conjunction; no retained or physical campaign follows.

Run `make v4-build104-fixed-block-test` and `make v4-build104-fixed-block-benchmark` with `PIXSEAL_GO_TOOLCHAIN=go1.26.0`. Existing evidence is preserved. See the [repository protocol](https://github.com/piggei/PixSeal/blob/main/docs/V4_BUILD104_FIXED_BLOCK_READER.md).

All100 slots, all40 pairs, ten Q/Q controls and stable source/binary/protocol hashes are retained. Reader means improve 3.68–8.87%; complete Generation4 changes -2.08% / -1.93% and Pool8 -2.45% / -4.08% across sessions1/2. Complete Gen4 misses 3% in both sessions, session2 includes an adverse pair, and strict reported-allocation equality also fails in some batches. The gate is not relaxed.

| session | work | qualified ms/op | candidate ms/op | change | favorable pairs |
|---|---|---:|---:|---:|---:|
| 1 | Generation4 | 52.285 | 51.198 | -2.08% | 4/4 |
| 1 | Pool8 | 101.423 | 98.939 | -2.45% | 4/4 |
| 2 | Generation4 | 52.573 | 51.558 | -1.93% | 3/4 |
| 2 | Pool8 | 102.485 | 98.308 | -4.08% | 4/4 |


Measured-binary assembly removes four inner DCT bounds-panic sites and adds two row-entry sites (14→12 total), with RGB/mapPoint unchanged. This is static compiler evidence, not dynamic CPU attribution. A later host/sandbox interruption happened after measurements; all original outputs/hashes were verified intact. The optional empty SSA report is excluded; preserved assembly supplies compiler evidence.

Six public tables and private raw evidence are frozen with checksums. Build104 stays test-only; qualified Build98 and previous Build93 remain. A possible separate next hypothesis is the historical generic reader's own fixed8 contract, preserving its sampling expressions; no Build105 implementation is claimed. No private physical/HMAC qualification or promotion was run.
