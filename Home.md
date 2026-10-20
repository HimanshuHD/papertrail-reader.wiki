# PaperTrail

A local-first PDF and EPUB reading library with saved reading positions, bookmarks, highlights, notes and reading insights.

## Current status
- Latest stable release: [v2.1.1](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.1).
- Previous stable release: [v2.1.0](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.0).
- Roadmap 2: release delivered; reliability closure pending.
- Roadmap 3: In progress. Startup loading, delivery validation and versioned-release acceptance are complete. The multiple-document workspace is implemented; v2.2.0 release acceptance, developer diagnostics and measured performance/reliability remain.

### Current checkpoint
- #130, #193, #44 and #175 are completed and closed.
- #211/#212 delivery tooling and channel-specific visual baselines are activated on main through #213.
- v2.1.1 was packaged from exact tagged source, checksum-verified, published, archived at an immutable version URL and explicitly promoted.
- The release-packaging draft-reuse correction was accepted on staging through #217 and activated on main through #218.
- A genuine rollback restored production from the newer #218 deployment to the acknowledged v2.1.1 package.
- Live assets and deployment receipts passed verification. Staging, previews and the immutable release archive were preserved.
- Production and immutable-release PDF positions/bookmarks remained isolated and survived promotion/rollback.
- #32 and #26 are completed and closed. Milestone 7 is closed.
- #219 main-to-staging history synchronization is complete.
- Independent document tabs/session restoration (#17), compact workspace UI (#224), and portable annotation JSON export (#239) are accepted on staging.
- Two-document **Split view** (#240/#18) merged through #243. Its staging integration found two reproducible failures: narrow tab-overflow menu bounds and wide WebKit EPUB pane-focus handling. Fixes are included in release PR #245.
- **v2.2.0 — Multiple-document workspace** is prepared in PR #245. Its latest Frontend CI, both production-path Browser E2E shards, and Candidate validation passed. Owner preview/review, merge and production/release verification remain pending.
- Latest stable production release remains **v2.1.1**. Milestone 8 remains open for accepted fix delivery, remaining manual Visual QA acceptance, Wiki publication and release reconciliation.

### Evidence

- [Release PR #245](https://github.com/HimanshuHD/papertrail-reader/pull/245)
- [Release validation 39445651871](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39445651871)
- [Release acceptance checklist #244](https://github.com/HimanshuHD/papertrail-reader/issues/244)
- [Previous main integration 39023483103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023483103)
- [Previous live rollback acceptance 39023626588](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023626588)

### Next

Complete release gate #244, then proceed to developer diagnostics #167 and measured performance/reliability #16 in milestone 9.

Split view supports independent reading; it performs no automated text/data comparison.

## Navigation
- [[Roadmaps]]
- [[Roadmap-2]]
- [[Roadmap-3]]
- [[Decisions]]

## Project links
- [Application](https://himanshuhd.github.io/papertrail-reader/#/app)
- [Issues](https://github.com/HimanshuHD/papertrail-reader/issues)
- [Releases](https://github.com/HimanshuHD/papertrail-reader/releases)

## Documentation ownership
Wiki pages define goals, scope, sequence and decisions.
Issues hold detailed requirements and acceptance checklists.
Milestones group delivery work.
Architecture, testing and implementation evidence remain alongside the code.