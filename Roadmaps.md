# Roadmaps

| Roadmap | Status | Outcome |
| --- | --- | --- |
| [[Roadmap-1]] | Completed | First browser PDF release — v1.0.0 |
| [[Roadmap-2]] | Release delivered; reliability closure pending | PDF/EPUB library, continuity, annotations and insights — v2.0.0 |
| [[Roadmap-3]] | In progress — workspace release acceptance and diagnostics/reliability remain | Startup loading, delivery validation and versioned-release acceptance completed through v2.1.1 |


## Current closure
[[Roadmap-3]] — v2.1.0 startup loading and v2.1.1 versioned delivery are released. Startup loading, delivery validation, channel-specific visual baseline adoption and versioned-release acceptance are completed.

#130, #44, #175 and #193 are completed and closed. All tracked issues in milestone 10 are closed; Milestone 10 is closed.

#26 and #32 are completed and closed, and milestone 7 is closed. Acceptance includes exact tagged-source packaging, checksum verification, published release assets, an immutable version URL, explicit promotion and a genuine rollback from a later production deployment to v2.1.1.

[Main integration 39023483103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023483103) and [rollback acceptance 39023626588](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023626588) passed. Live assets/receipts, staging/preview preservation and separate production/release PDF positions/bookmarks were verified.

#219 main-to-staging history synchronization is complete.

Tabs/session restoration (#17), compact workspace UI (#224) and annotation JSON export (#239) are accepted on staging.

Split view (#240/#18) is implemented through #243. Final staging integration failed with **440 passed, 2 failed and 12 skipped**. Release PR #245 includes fixes for both failures; its latest required CI and both production-path browser shards passed. #240/#18 remain open pending accepted delivery and synchronization of the fixes back to staging.

**Production v2.2.0 is verified after #245, main integration 39452365103 and acknowledged live receipt. The v2.2.0 GitHub Release remains a draft pending exact-tag packaging; latest published GitHub Release is v2.1.1. Milestone 8 remains open.**

#246 merged the release fixes and main ancestry back to staging; integration 39453494002 is awaiting browser/publication acceptance. Requested manual Visual QA retained reports and 36 passing repeat-stability comparisons, but its source became stale when #246 merged during capture. #230 remains open; no baseline adoption occurred.

Roadmap 2 release is delivered; its remaining #16 measurements are explicitly tracked in the later Roadmap 3 phase and are not marked completed. #129 is completed.

## Next increments

Complete v2.2.0 release gate #244:

- [x] Owner reviewed and merged release PR #245.
- [x] Main integration 39452365103 verified production v2.2.0 source/assets and acknowledged receipt.
- Verify exact-tag packaging, reviewed release assets/checksum and immutable version delivery.
- Complete #230 current-source manual passing/mismatch report acceptance; manual-only policy is activated on main.
- [x] Wiki publication #241 completed; current release-state updates are maintained here.
- Verify post-merge #246 staging browser/publication acceptance for synchronized release metadata and fixes.
- Reconcile remaining issues and close milestone 8 after actual acceptance.

After milestone 8 acceptance, proceed to developer diagnostics #167 and measured performance/reliability #16 in milestone 9.

Visual QA is user-dispatched only and independent of functional CI and delivery. Running it does not automatically approve or replace baselines.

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