# Roadmaps

| Roadmap | Status | Outcome |
| --- | --- | --- |
| [[Roadmap-1]] | Completed | First browser PDF release — v1.0.0 |
| [[Roadmap-2]] | Release delivered; reliability closure pending | PDF/EPUB library, continuity, annotations and insights — v2.0.0 |
| [[Roadmap-3]] | In progress — reading workspace and diagnostics/reliability remain | Startup loading, delivery validation and versioned-release acceptance completed through v2.1.1 |


## Current closure
[[Roadmap-3]] — v2.1.0 startup loading and v2.1.1 versioned delivery are released. Startup loading, delivery validation, channel-specific visual baseline adoption and versioned-release acceptance are completed.

#130, #44, #175 and #193 are completed and closed. All tracked issues in milestone 10 are closed; Milestone 10 is closed.

#26 and #32 are completed and closed, and milestone 7 is closed. Acceptance includes exact tagged-source packaging, checksum verification, published release assets, an immutable version URL, explicit promotion and a genuine rollback from a later production deployment to v2.1.1.

[Main integration 39023483103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023483103) and [rollback acceptance 39023626588](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023626588) passed. Live assets/receipts, staging/preview preservation and separate production/release PDF positions/bookmarks were verified.

#219 is the final history-only main-to-staging synchronization and changes no files. Its merge/integration is the remaining branch reconciliation step.

Roadmap 2 release is delivered; its remaining #16 measurements are explicitly tracked in the later Roadmap 3 phase and are not marked completed. #129 is completed.

## Next increments
Complete #219's history-only synchronization and verify its integration. Then implement independent document tabs and session restoration #17, followed by split view/export #18, developer diagnostics #167 and measured performance/reliability #16.

## Release history
- [v2.1.1 — Versioned delivery and visual regression reliability](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.1)
- [v2.1.0 — Startup loading](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.0)
- [v2.0.0 — PDF and EPUB reading library](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.0.0)
- [v1.0.0 — First browser PDF release](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v1.0.0)


## Planning ownership
Wiki pages define goals, scope and sequence.
Issues own requirements and acceptance.
Milestones group delivery work.


## Planning rules
- Implement one increment at a time.
- Create the next implementation branch after the previous increment merges.
- Record incomplete scope as transferred or deferred, never as completed.
- Keep issue checklists authoritative rather than duplicating them here.


See [[Decisions]] for scope changes.