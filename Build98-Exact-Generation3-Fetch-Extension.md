# Build98 — qualified exact Generation3 fetch extension

**Current qualified smartphone baseline: Build98. Previous: Build93. Production integration: CLOSED / PASS.**

Build98 reuses the already-qualified Build84 exact RGB/FoldScore reader for Generation3 single, pair, continuation and sibling scoring. It adds zero image-sized memory. Generation4, Build90 ordered qualification and Build93 protected-residue reuse remain unchanged. Geometry remains public-only and the complete bank freezes before protected decoding.

The qualified Go 1.26.0/i3-13100T complete-Generation3 public benchmark improved 23.513 → 21.304 ms/op (-9.40%), with unchanged allocations. Retained Build93/Build98 AB/BA preserved exact semantics and improved Generation3 in all four pairs. Two independent nine-photo physical matrices each passed 9/9, then the normal `v4-extract-phone` integration matrix independently passed 9/9. The archived integration evidence and checksum were verified during final documentation closure on 2026-10-23.

Nine-photo PASS means five marked captures authenticate, three unmarked controls reject and B/angle remains the expected rejection. B/mild retains 79,259 geometry evaluations, bank 937, 935 qualified, 691 logical decode candidates and 696 protected sampling passes / 2,086 profile derivations. Its Gen3 counters are 23,024 FoldScores / 29,470,720 block reads. B/angle retains 334,857 evaluations, bank 6,198, zero qualified/protected decode and 76,817 Gen3 FoldScores / 98,325,760 reads.

Normal `v4-extract-phone` and `v4-extract-phone-build98` share the qualified Build98 implementation. `v4-extract-phone-build93` pins the previous baseline. Build95 and Build97 remain rejected experiments.

Source-checkout evidence: `docs/qualified-baselines/build98-benchmark-summary.tsv`, `build98-paired-summary.tsv`, `build98-phone-performance.tsv` and `build98-production-integration.tsv`. Integration is wiring evidence, not a third performance sample. Private images, raw logs, keys and payloads stay outside the Wiki.

```sh
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build98-gen3-fetch-test
PIXSEAL_GO_TOOLCHAIN=go1.26.0 make v4-build98-phone-production-integration-test
```

See [Testing and Qualification](Testing-and-Qualification), [Architecture](Architecture) and [Roadmap](Roadmap). The next research build must profile unchanged Build98 before choosing any runtime optimization.
