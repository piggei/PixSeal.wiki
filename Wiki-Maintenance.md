# Wiki Maintenance

This Wiki is the **current navigable documentation** for PixSeal. The source repository remains the authoritative place for documentation that must travel with an exact code snapshot.

## Keep in the source repository

Examples include:

- `README.md`
- `CHANGELOG.md`
- `HISTORY.md`
- `TODO.md`
- `LICENSE`
- `NOTICE`
- algorithm/specification documents
- build qualification documents
- private-corpus policy

A historical source checkout should remain understandable without depending on the live Wiki.

## Use the Wiki for

- onboarding;
- architecture overviews;
- current Format-v3/v4 explanations;
- physical recovery narratives;
- testing interpretation;
- project history summaries;
- roadmap and FAQ.

## Updating after a new qualified build or research snapshot

1. update the version/status on `Home.md` and `_Footer.md`; state the latest documented research build separately from the latest qualified milestone, and label a deliberately limited documentation scope rather than treating it as the source `VERSION`;
2. update the affected technical page rather than adding build notes everywhere;
3. update `Development-History.md` with the milestone;
4. update `Testing-and-Qualification.md` with the new official report;
5. update `Roadmap.md` to reflect the new limiting stage;
6. update the Go/toolchain compatibility page when the qualified compiler/image-decoder boundary changes;
7. preserve the distinction between qualified facts and open research.

Use final decision tables and completed reports to reconcile older pending checklists or candidate descriptions. Keep source/race tests, local benchmarks, retained two-case comparisons, complete nine-photo promotion gates and production-entry-point integration evidence distinct. Failed or incomplete runs must not become timing or qualification evidence. Publish non-sensitive summaries and source-checkout references; keep private corpus images, keys, payloads and raw diagnostic logs out of the Wiki.

## Git workflow

After the Wiki has an initial page on GitHub, clone its dedicated Git repository:

```sh
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.wiki.git
```

Copy/update these files, then:

```sh
git add .
git commit -m "Update PixSeal wiki"
git push
```

Only changes pushed to the Wiki repository's default branch are published by GitHub.
