# PaperTrail

A local-first PDF and EPUB reading library with saved reading positions, bookmarks, highlights, notes and reading insights.

## Current status
- Latest stable release: [v2.1.1](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.1).
- Previous stable release: [v2.1.0](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.0).
- Roadmap 2: release delivered; reliability closure pending.
- Roadmap 3: in progress; startup loading, delivery validation and versioned-release acceptance are completed. Reading workspace, developer diagnostics and measured performance/reliability remain.

Current checkpoint:
- #130, #193, #44 and #175 are completed and closed.
- #211/#212 delivery tooling and channel-specific visual baselines are activated on main through #213.
- v2.1.1 was packaged from exact tagged source, checksum-verified, published, archived at an immutable version URL and explicitly promoted.
- The release-packaging draft-reuse correction was accepted on staging through #217 and activated on main through #218.
- A genuine rollback restored production from the newer #218 deployment to the acknowledged v2.1.1 package.
- Live assets and deployment receipts passed verification. Staging, previews and the immutable release archive were preserved.
- Production and immutable-release PDF positions/bookmarks remained isolated and survived promotion/rollback.
- #32 and #26 are completed and closed. Milestone 7 is closed.
- #219 is the final history-only main-to-staging synchronization; it changes no files.

Evidence:
- [Main integration 39023483103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023483103).
- [Live rollback acceptance 39023626588](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023626588).

Next: merge and verify #219, then refine #17 independent document tabs and session restoration.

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