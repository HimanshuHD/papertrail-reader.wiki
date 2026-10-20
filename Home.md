# PaperTrail

A local-first PDF and EPUB reading library with saved reading positions, bookmarks, highlights, notes and reading insights.

## Current status
- Latest published GitHub Release: [v2.1.1](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.1).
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
- Two-document **Split view** (#240/#18) merged through #243. Its staging integration found two reproducible failures: narrow tab-overflow menu bounds and wide WebKit EPUB pane-focus handling. Fixes were accepted through #245/#246; #240 and parent #18 are closed.
- **v2.2.0 — Multiple-document workspace** is deployed to production after owner merge of #245 at `dcac149b84f74eaf2fa0effb9225ae2da1f7e797`. Candidate validation and 442 browser cases passed (12 intentional skips); integration 39452365103 verified live identity/assets and acknowledged receipt.
- #246 synchronized the release fixes and main ancestry into staging. Integration 39453494002 passed 442 browser cases, 12 intentional skips, zero failures/flakes, live assets and acknowledged receipt. Production and staging share the accepted v2.2.0 tree.
- The v2.2.0 GitHub Release draft is prepared against the exact merge. Tag creation, package/checksum verification, published release assets and immutable archive remain pending in #244.
- #230 manual-only Visual QA is completed after fresh runs on open #247: staging 39456031607 retained 24 assertion passes, 18 passing/18 expected mismatching baseline cases; preview 39455894499 passed 36 repeat-stability comparisons. Both report sets have no stale or missing evidence. Overall comparison failures remain visible; no baseline adoption. Earlier #246 captures remain historical/stale.
- Production runs **v2.2.0**; the latest published GitHub Release remains **v2.1.1** until verified packaging/publication. Milestone 8 remains open for the exact remote tag, verified package/GitHub Release/immutable archive and final documentation PR #247 under #244.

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