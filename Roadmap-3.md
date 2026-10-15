# Roadmap 3 — Delivery preparation and reading workspace

Status: In progress — v2.1.0 is released; startup loading is delivered and delivery reliability closure remains in progress.
Parent: [#107](https://github.com/HimanshuHD/papertrail-reader/issues/107).
Released increment: [v2.1.0 — startup loading](https://github.com/HimanshuHD/papertrail-reader/releases/tag/v2.1.0). No further release version/date is committed.
Release date and final Roadmap 3 version: not committed.

## Baseline

v2.0.0 is released. Roadmap 2 is marked release delivered; reliability closure pending. Remaining measurements stay explicitly tracked rather than accepted as completed.

Remaining #16 performance/reliability measurements were transferred to this roadmap's later phase; they are not marked completed.

Wiki publication/tracking migration #146 and the earlier release-only Browser E2E gate #129 are completed. #130 owns the remaining acceptance of that gate with the staging model.

Staging implementation #170, browser corrections #172 and channel-URL reporting #174 are merged. Stable staging and manual preview #173 are accepted. Cleanup run 38363760524 succeeded and preview #173 is retired.

The shared staging/production publisher is activated on main. Main/staging have an active strict Candidate validation ruleset. Controlled staging rollback/hold/restoration, acknowledged reconciliation no-op, channel-specific synthetic PDF/EPUB metadata isolation and owner native-folder access are recorded. Queued-cancellation recovery and staging synchronization are accepted; the #206 lifecycle correction still needs reviewed default-main activation.

## Delivery closure checkpoint — 15 October 2026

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

Milestone 10 is created and assigned. #171, #44 and #175 are closed; #130 and visual-baseline follow-up #193 remain open. Do not close the milestone while required acceptance remains unfinished.

Milestones and issue checklists hold current progress. This Wiki page records scope, sequence and decisions. Repository planning tables remain historical.

## Phase 1 — Delivery foundation and versioned releases

Milestone: [Roadmap 3 — Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7).

- #26: coordinate remaining web-delivery acceptance.
- #32: tagged commit/version validation, release artifacts, immutable version URLs, explicit promotion/rollback and retention acceptance.

#26 remains the parent delivery tracker. #130/#44 move into the new increment for their remaining live acceptance; that move does not complete their outstanding work or this Preparation milestone.

## Phase 2 — Startup loading and delivery validation

Milestone: [Roadmap 3 — Startup loading and delivery validation](https://github.com/HimanshuHD/papertrail-reader/milestone/10).
Target minor release: **v2.1.0**.
Release acceptance coordinator: [#175](https://github.com/HimanshuHD/papertrail-reader/issues/175).

### Scope

- [#171](https://github.com/HimanshuHD/papertrail-reader/issues/171): full-page branded startup loading screen using the owner's book illustration, page-turn animation, stage/status feedback, honest progress, error/retry, responsive layout and reduced motion.
- [#130](https://github.com/HimanshuHD/papertrail-reader/issues/130): continue in progress while the loading feature exercises ready PR CI, manual previews, staging integration, release Browser E2E, main promotion and environment isolation.
- [#44](https://github.com/HimanshuHD/papertrail-reader/issues/44): validate integrated queue/reconciliation/receipt behavior against real overlapping, missed or cancelled publication, cleanup and no-op recovery.
- [#175](https://github.com/HimanshuHD/papertrail-reader/issues/175): retain v2.1.0 source/run/preview/production/tag evidence and coordinate final acceptance/reconciliation.

#171 is accepted and closed, including recorded startup-impact measurement. #44 and #175 are accepted and closed; #130 remains in progress for reviewed main activation in #208. Design QA report usability #177 is accepted and closed; exact regression-baseline adoption/approval remains separately tracked in #193.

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

### Completion

The loading feature is visually accepted; current staging/release candidates pass required checks; production identity and retained release evidence are verified; owner settings are applied; cleanup/recovery/rollback/isolation criteria pass; and issues/PRs/milestones are reconciled. No checklist is completed solely because code exists or a milestone assignment changes.

## Phase 3 — Reading workspace

Milestone: [Roadmap 3 — Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8).

- #17: independent document tabs and session restoration.
- #18: split reading/comparison and portable annotation export.

Implement session/resource isolation before split view and export. These are later Roadmap 3 increments, not required scope for v2.1.0.

## Phase 4 — Developer diagnostics and reliability

Milestone: [Roadmap 3 — Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9).

- #167: developer-only performance panel.
- #16: measured indexing/rendering/memory budgets and reliability evidence.

The panel provides lifecycle timings, resource counters, supported memory readings and local JSON export. Default production builds exclude diagnostic instrumentation. Unavailable metrics are labelled accurately. Document content and annotation text are excluded from exports.

The panel supports measurements; it does not replace browser process-memory profiling or heap snapshots.

## Delivery model

- Feature/fix PRs target staging.
- Ready staging PRs run frontend CI; previews publish manually from accepted current candidates.
- Accepted staging merges run exact-artifact Browser E2E before stable staging publication.
- Reviewed release/<version> and hotfix/* PRs target main and run production-candidate frontend/Browser E2E.
- Accepted main merges promote the saved production artifact and run live verification.
- Synchronize release/hotfix fixes back to staging and active release branches.
- Docs-only changes retain validation; publication/full E2E may skip when the website is unchanged.
- Metadata events cannot satisfy required checks through a skipped gate. The static Candidate validation gate verifies actual current ready candidate acceptance; #206 skips closed/draft lifecycle jobs and remains pending default-main activation. Automatic preview lifecycle cleanup is activated on main.
- Use the activated trusted shared publisher for staging, production, previews and recovery; verify channel identity/assets and acknowledgement.

Implement one progressive increment/branch at a time. Minor presentation cleanup to workflow job routing is optional and is not a substitute for acceptance.

## Boundaries

Desktop/Tauri #4/#23/#27 remains deferred.
No cloud sync or release-date commitment is included.
v2.1.0 is an incremental release, not completion of all Roadmap 3 milestones.

## Roadmap completion

Required increments are accepted and merged, release evidence is retained, production identity is verified, and issues/milestones are reconciled.

Transferred or deferred work remains explicitly tracked.
