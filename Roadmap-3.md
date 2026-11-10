# Roadmap 3 — Delivery preparation and reading workspace

**Status** — Final release review. Milestones 7, 10 and 8 are closed.
Milestone 9 remains open for [#16](https://github.com/HimanshuHD/papertrail-reader/issues/16).

**Released increments** — [v2.1.0](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.0)
startup loading, [v2.1.1](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.1)
versioned delivery, and [v2.2.0](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.2.0)
multiple-document workspace.

**Proposed final release** — v2.3.0, pending scope acceptance and release delivery.

## Baseline

v2.0.0 is released. Roadmap 2 is marked release delivered; reliability closure pending. Remaining measurements stay explicitly tracked rather than accepted as completed.

Remaining #16 performance/reliability measurements were transferred to this roadmap's later phase; they are not marked completed.

Wiki publication/tracking migration #146, release-only Browser E2E gate #129 and staging-model acceptance/planning reconciliation #130 are completed and closed.

Staging implementation #170, browser corrections #172 and channel-URL reporting #174 are merged. Stable staging and manual preview #173 are accepted. Cleanup run 38363760524 succeeded and preview #173 is retired.

The shared staging/production publisher is activated on main. Main/staging use the strict Candidate validation ruleset. Controlled recovery, queued-cancellation handling, acknowledged reconciliation no-op, channel isolation and owner native-folder access are accepted.

The #206 lifecycle correction was activated through #208 and synchronized through #209. Versioned-release tooling and channel-specific visual baselines from #211/#212 were activated on main through #213. The draft-reuse correction was accepted through #217/#218.

v2.1.1 completed exact tagged-source packaging, checksum verification, release publication, immutable archive delivery, explicit promotion and a genuine rollback from a later production deployment. #26/#32 and milestone 7 are closed. #219 remains the final history-only branch synchronization.


## Delivery closure checkpoint — 17 October 2026 — final release acceptance

- #130's technical acceptance and Wiki/planning reconciliation are completed; the issue is closed.
- #193 channel-specific visual baseline adoption is completed and closed.
- #213 activated the accepted versioned-release tooling and visual baseline changes on main.
- v2.1.1 is tagged at exact reviewed source 4f33209f365947e799f58d102a5abc3423b8765d. Package checksums and build manifests were verified before publication.
- The published package was archived at the immutable releases/v2.1.1/ URL and explicitly promoted to production.
- #217 corrected release packaging to reuse an existing eligible draft. Staging integration passed; #218 activated the correction on main.
- [Main integration 39023483103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023483103) successfully deployed newer main source 3667569 and verified live assets and acknowledgement.
- [Rollback acceptance 39023626588](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39023626588) genuinely restored production from that newer deployment to v2.1.1's acknowledged package.
- Rollback live assets and receipt verification passed. Staging, previews and the immutable release record were preserved.
- After reload and file reselection, production retained its page-2 position and production bookmark; the immutable release retained its separate page-1 position and release bookmark.
- #32 and #26 are completed and closed. Milestone 7 is closed.
- #219 is the final history-only main-to-staging synchronization: zero changed files and Candidate validation passed; owner merge/integration remains pending at this checkpoint.
- Original v2.1.0 and published v2.1.1 assets remain unchanged.
- Roadmap 3 continues with #17, #18, #167 and #16. Roadmap 2 remains release delivered; reliability closure pending.


## Historical delivery checkpoint — 17 October 2026 — staging acceptance

- #208 main lifecycle activation and production publication are accepted.
- #209 main-to-staging ancestry synchronization is merged. Integration 38840481631 passed; browser/publication skipped appropriately because content was unchanged.
- #211 versioned-release implementation is merged as staging 8cea170. Integration 38848364447 passed browser acceptance, publication and live receipt verification.
- #212 visual baseline adoption is merged as staging 99057754b6fdaad40f7e161ca72d63ce266c0d2a.
- [Integration 39004858684](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39004858684) passed candidate/tree/checksum verification, both Browser E2E shards (322 passed, 12 skipped), 24 staging capture assertions and all 36 approved staging image comparisons.
- Staging publication, live identities/critical assets and acknowledgement passed. Desired deployment state equals the successful receipt. Accepted candidate: 39004582263. Production remained unchanged.
- #193 is completed and closed. #44/#175 remain completed and closed.
- #130 technical acceptance is complete; final Wiki/planning reconciliation remains before closure. Milestone 10 stays open until that reconciliation is confirmed.
- Milestone 7 remains open for #26/#32. Implementation is integrated on staging; reviewed main activation and an actual owner-approved tag/package/version-URL/promotion/rollback rehearsal remain.
- Existing v2.1.0 and its original tag remain unchanged. Roadmap 2 remains release delivered; reliability closure pending because #16 measurement acceptance is separate.


## Historical delivery closure checkpoint — 15 October 2026

- Owner merged #206 to staging 08b1925f16d922f3adce761fe5e7a4e9e56854c2. Integration 38679037103 passed both browser shards and publisher 116241495267, including live identity/assets and acknowledgement. Saved desired state equals receipt; production and retired previews are preserved. No new staging error was found.
- [Main activation PR #208](https://github.com/HimanshuHD/papertrail-reader/pull/208) promotes the five exact reviewed #206 files on hotfix/130-promote-ci-lifecycle, source f8aafd2d2e522488894904135b858a33eb330890. Frontend passed; production Browser E2E/Candidate validation and owner main merge/publication/back-sync remain pending at this checkpoint. #130 stays in progress.
- Milestone 7 remains open with exactly #26 and #32 (four prior PRs closed). #26 is the delivery parent, with #44 accepted/closed; #32 still needs tag/package validation, versioned release artifacts/immutable URLs and release-specific promotion/rollback/retention acceptance. Existing channel rollback is partial evidence, not completion.
- #193 remains open for owner review of artifact 11901662525 from run 38578346243/source 2d89f9c. Review comparison.html and the 36 baseline states; explicitly approve the exact set or record actionable findings. The assistant can then prepare a separate reviewed baseline PR and perform stability/staging/production regression acceptance. No baseline approval is inferred from capture or report usability.
- #44/#175 remain completed. Milestone 10 remains open for #130 activation and #193 baseline acceptance. v2.1.0 and its release tag remain unchanged.


## Historical delivery closure checkpoint — 14 October 2026

- #205 main source ba29ae9 is published; 38572316862 attempt 1 passed live identity/assets and receipt. #203 is merged to staging 726f987; candidate 38573122270 and integration 38573601134 passed both browser shards, publication and acknowledgement.
- #44 is accepted and closed. Read-only queue hold 38577359506 concurrently queued main/staging publication and #207 retirement. Main publisher 115898014364 cancelled with zero steps; supported main retry 115898621881 and staging retry 115898091492 succeeded as acknowledged no-ops. Retirement 38577452038/job 115899610165 performed a real deployment. Final desired state equals receipt, preserving both stable sources and all required retired previews.
- #175 is accepted and closed. Native-folder owner confirmation and synthetic channel-specific PDF/EPUB metadata/file-access isolation are retained. Live Chromium runner 38576939397/job 115896415611 verified draft:true, exact PR #207/published SHA and the rendered draft notice; screenshot/status artifact 11901645360 retains evidence. #207 closed without merge and its retired page links to staging. Cloud-browser channel.json blocking is not misrepresented as a visual pass.
- [PR #206](https://github.com/HimanshuHD/papertrail-reader/pull/206) fixes false closed/draft metadata failures while retaining required ready-PR validation and provenance. 77 pipeline and 316 unit/component tests pass. Final source 2d89f9c passed CI 38578346243. Draft and closed disposable-PR lifecycle jobs skipped correctly; ready metadata verified its real candidate.
- #130 remains in progress until reviewed #206 staging merge/integration and default-main promotion/activation. Milestone 10 remains open for this work and #193 exact visual-baseline approval. Captures are evidence, not owner approval; no baselines were changed.
- #32 retains broader versioned-release requirements. #16 measurements remain deferred to the later reliability phase. Published v2.1.0 and its tag are unchanged. Dated failure/pending checkpoints remain historical evidence.

## Goals

1. Establish dependable staging-to-production delivery.
2. Add a polished, accessible startup-loading experience.
3. Add isolated multi-document reading.
4. Improve developer diagnostics and record performance budgets.

## Milestones

| Milestone                                                                                                                                | Scope                                                                    | Issues                |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------- |
| [Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7)                                                               | Broader web delivery coordination and remaining versioned-release policy | #26, #32              |
| [Startup loading and delivery validation](https://github.com/HimanshuHD/papertrail-reader/milestone/10) | Startup screen and real v2.1.0 staging-to-production/recovery acceptance | #171, #130, #44, #175, #193 |
| [Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8)                                               | Independent tabs, session restoration, split view and export             | #17, #18              |
| [Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9)                                               | Developer diagnostics and measured performance/reliability evidence      | #167, #16             |

Milestone 10: #171, #130, #44, #175 and #193 are completed and closed. All tracked issues are closed; The milestone is closed.

Milestone 7: #26/#32 are completed and closed, and the milestone is closed following v2.1.1 packaging, publication, immutable archive, explicit promotion and genuine rollback acceptance.

Milestones and issue checklists hold current progress. This Wiki page records scope, sequence and decisions. Repository planning tables remain historical.

## Phase 1 — Delivery foundation and versioned releases

Milestone: [Roadmap 3 — Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7).

- #26: coordinate remaining web-delivery acceptance.
- #32: tagged commit/version validation, release artifacts, immutable version URLs, explicit promotion/rollback and retention acceptance.

Completed through v2.1.1. #26 and #32 are accepted and closed. Live evidence covers exact tagged-source/version validation, checksummed release packaging, published durable release assets, immutable version URLs, explicit promotion, genuine rollback from a later production deployment, live acknowledgement and channel/data isolation. Milestone 7 is closed. #219 is the remaining history-only branch synchronization.

## Phase 2 — Startup loading and delivery validation

Milestone: [Roadmap 3 — Startup loading and delivery validation](https://github.com/HimanshuHD/papertrail-reader/milestone/10).
Target minor release: **v2.1.0**.
Release acceptance coordinator: [#175](https://github.com/HimanshuHD/papertrail-reader/issues/175).

### Scope

- [#171](https://github.com/HimanshuHD/papertrail-reader/issues/171): full-page branded startup loading screen using the owner's book illustration, page-turn animation, stage/status feedback, honest progress, error/retry, responsive layout and reduced motion.
- [#130](https://github.com/HimanshuHD/papertrail-reader/issues/130): completed staging-model acceptance covering ready PR CI, manual previews, staging integration, release Browser E2E, main promotion and environment isolation.
- [#44](https://github.com/HimanshuHD/papertrail-reader/issues/44): validate integrated queue/reconciliation/receipt behavior against real overlapping, missed or cancelled publication, cleanup and no-op recovery.
- [#175](https://github.com/HimanshuHD/papertrail-reader/issues/175): retain v2.1.0 source/run/preview/production/tag evidence and coordinate final acceptance/reconciliation.

#171, #130, #44 and #175 are accepted and closed. #130 includes main activation, staging synchronization and completed Wiki/planning reconciliation. Design QA reporting #177 and channel-specific baseline adoption #193 are accepted and closed. #212's staging browser, pixel-comparison and live delivery evidence is retained in integration 39004858684.

### Progressive delivery

1. Implement #171 on one branch from updated staging. Continue #130 validation alongside it; do not create a second duplicate staging implementation.
2. Open a draft staging PR, mark ready, verify frontend/candidate acceptance and new-commit invalidation.
3. Manually publish the accepted PR preview and review loading behavior, theme/responsive/reduced-motion states and startup impact.
4. Merge to staging; run Browser E2E on the exact saved staging artifact, publish stable staging and verify identity/assets/receipt.
5. Complete owner branch protections and live #44 recovery/cleanup/no-op checks using the final workflow set.
6. Prepare release/2.1.0 from an accepted staging revision. Update package.json/package-lock.json and reviewed release notes.
7. Ready release PR to main runs frontend and production-path Browser E2E. Publish an optional release preview and compare with the selected staging revision.
8. Owner merges the accepted release; promote its saved artifact without repeating full frontend/E2E on an identical merged tree.
9. Verify production assets/identity/receipt, preserve staging, and activate the new default-branch schedules and cleanup/recovery handlers.
10. Tag/publish v2.1.0 against the exact accepted main revision; synchronize release fixes and version metadata back to staging.
11. Record rollback/hold and storage-isolation acceptance; reconcile issues, PR checklists, Wiki and milestone from evidence.

Production loading progress reflects actual initialization stages and keeps actionable error/retry states. Preview builds have the accepted seven-second animation review hold. Existing library/document-local loaders retain their own lifecycle.

### #32 validation during v2.1.0

This increment can supply evidence for package/branch/version consistency, reviewed source promotion, build checksums, exact production/tag identity and known-published channel rollback.

It does not automatically implement tagged-commit workflow validation, distributable release packaging, immutable releases/vX.Y.Z URLs or long-term retention. Keep #32 in Preparation and retain its unchecked criteria unless those capabilities are implemented and exercised. A minor feature release is not proof of every versioned-release requirement.

Subsequent acceptance — 17 October 2026: #211's versioned-release tooling was activated on main through #213 and exercised using v2.1.1. Exact tagged-source packaging, checksums, published release assets, immutable version URLs, explicit promotion and genuine rollback from a later deployment all passed live acceptance. Production/release saved-data isolation and channel preservation were verified. #32 and parent #26 are completed and closed; milestone 7 is closed. This later evidence does not retroactively change the original v2.1.0 release's scope.

### Completion

The loading feature is visually accepted; current staging/release candidates pass required checks; production identity and retained release evidence are verified; owner settings are applied; cleanup/recovery/rollback/isolation criteria pass; and issues/PRs/milestones are reconciled. No checklist is completed solely because code exists or a milestone assignment changes.

## Phase 3 — Reading workspace

Milestone: [Roadmap 3 — Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8).

- #17: independent document tabs and session restoration — accepted through #237/#238.
- #224: compact workspace, collapsible library, footer and tab UI — accepted with the combined workspace.
- #239: portable current-document annotation JSON export — accepted through #242. Export is disabled when there are no saved annotations.
- #240/#18: optional two-document **Split view** — accepted through #245/#246; both issues closed completed.
- #244: v2.2.0 release preparation and milestone acceptance, implemented through release PR #245.

### Split view behavior

Read two different PDF/EPUB documents with independent navigation, settings and annotations. Only the focused pane owns shortcuts and active reading time. Swap changes pane order; selecting a third tab replaces the focused slot.

Two columns appear when the available reader workspace is at least **960px** wide. Below that, explicit Show controls switch the visible document. Split arrangements are transient across reload; existing per-document saved state remains.

Split view performs no automated text/data comparison, difference highlighting, linked scrolling or synchronized annotations. Three-or-more-pane layouts are outside this increment.

PDF supports two-page viewing. EPUB remains scrolling-only.

Visible split readers remain mounted. Hidden readers retain the five-minute inactive-reader policy. This is lifecycle behavior, not certification of total browser-process memory budgets.

### Acceptance and release state

#243 staging integration failed with **440 passed, 2 failed and 12 skipped**. The failures concerned:

- Chromium 320px: tab-overflow menu extending beyond the viewport.
- WebKit 1440px: clicking EPUB content did not transfer pane-focus ownership.

Both fixes are included in [PR #245](https://github.com/HimanshuHD/papertrail-reader/pull/245).

Latest release CI [39445651871](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39445651871) passed:

- Frontend validation and build.
- Both production-path Browser E2E shards.
- Candidate validation.

Owner reviewed and merged #245 at `dcac149b84f74eaf2fa0effb9225ae2da1f7e797`. **Production runs v2.2.0**. Integration [39452365103](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39452365103) verified live identity/assets and acknowledged receipt. Release Browser E2E passed **442 cases, 12 intentional skips, zero failures/flaky cases**.

#246 staging merge `6ea91d71fbad4769bb6434299be5205fa6873ed7` is accepted. Integration [39453494002](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39453494002) passed **442 cases,12 intentional skips,zero failed/flaky**, publication/live identities/assets and acknowledged receipt. Production and staging share accepted tree `6e77ad7cbe6ee1098de5a587e1b0f1aa7f1e0389`, version2.2.0. #240/#18 are closed.

Latest published GitHub Release is **v2.2.0** (21 October 2026), tagged at exact accepted main merge dcac149b84f74eaf2fa0effb9225ae2da1f7e797. Package run39459183661 passed; checksum `1fa65c217ff552d96613034a6455d033da250ef4dc037a31ed41e8b40f6546e0`, both manifests and payload hashes independently verified. Archive run39535141495 passed live identity/assets checks and acknowledged receipt 4ae87ce. Production/staging/v2.1.1 were preserved. The archived app opens ready with Release archive · v2.2.0. Owner merged documentation #247; documentation-only integration passed. No explicit package promotion or new rollback rehearsal was performed for this version.

#230 manual-only reporting acceptance is complete. Fresh runs on open #247 used immutable head c82deab3c9dde37e1f3c6ba3035b9a4702791207: [staging39456031607](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39456031607) had24 capture passes and18 passing/18 expected mismatching baseline cases; [preview39455894499](https://github.com/HimanshuHD/papertrail-reader/actions/runs/39455894499) had36 passing repeat-stability comparisons. Both complete artifact sets were independently inspected: evidence=captured, stale=false, missing=[]. Overall visual workflows fail on expected older-baseline differences; no green visual-regression or baseline-adoption claim. Earlier #246 captures remain explicitly historical/stale. The later documentation revision records these immutable results and is not a new capture.

Workspace release gate #244 is completed and closed. Milestone 8 is closed with zero open and 20 closed issues/PRs (21 October 2026). Saved-data namespace isolation is retained in the exact tagged source and accepted unit coverage; this archive operation did not mutate user reading data. No fresh seeded-data browser persistence rehearsal is claimed.

Visual QA is manual-only and independent of CI/delivery. Approved baselines remain unchanged.

Diagnostics #167 and broader measured reliability/performance #16 remain in milestone 9.

## Phase 4 — Developer diagnostics and reliability

Milestone: [Roadmap 3 — Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9).

- #167: developer-only performance panel.
- #16: measured indexing/rendering/memory budgets and reliability evidence.

The panel provides lifecycle timings, resource counters, supported memory readings and local JSON export. Default production builds exclude diagnostic instrumentation. Unavailable metrics are labelled accurately. Document content and annotation text are excluded from exports.

The panel supports measurements; it does not replace browser process-memory profiling or heap snapshots.

**Final increment.** #167 completed opt-in diagnostics. #304 closed after
owner manual acceptance and staging verification. Staging includes the PDF
component window, EPUB cleanup and scroll work, EPUB compatibility and fonts,
compact notices and document links. #16 tracks final acceptance of the
generated workload targets and their evidence scope.
[Release and issue inventory](https://github.com/HimanshuHD/papertrail-reader/pull/319)

## Delivery model

- Feature/fix PRs target staging.
- Ready staging PRs run frontend CI; previews publish manually from accepted current candidates.
- Accepted staging merges run exact-artifact Browser E2E before stable staging publication.
- Reviewed release/<version> and hotfix/* PRs target main and run production-candidate frontend/Browser E2E.
- Accepted main merges promote the saved production artifact and run live verification.
- Synchronize release/hotfix fixes back to staging and active release branches.
- Docs-only changes retain validation; publication/full E2E may skip when the website is unchanged.
- Metadata events cannot satisfy required checks through a skipped gate. The static Candidate validation gate verifies actual current ready candidate acceptance. #206's closed/draft lifecycle correction is activated on main through #208. Automatic preview lifecycle cleanup is activated on main.
- Use the activated trusted shared publisher for staging, production, previews and recovery; verify channel identity/assets and acknowledgement.

Implement one progressive increment/branch at a time. Minor presentation cleanup to workflow job routing is optional and is not a substitute for acceptance.

## Boundaries

Desktop/Tauri #4/#23/#27 remains deferred.
No cloud sync or release-date commitment is included.
v2.1.0 is an incremental release, not completion of all Roadmap 3 milestones.

## Roadmap completion

Required increments are accepted and merged, release evidence is retained, production identity is verified, and issues/milestones are reconciled.

Transferred or deferred work remains explicitly tracked.
