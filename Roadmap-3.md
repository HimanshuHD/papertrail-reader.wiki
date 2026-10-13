# Roadmap 3 — Delivery preparation and reading workspace

Status: In progress — staging is live; startup-loading increment and production workflow validation planned.
Parent: [#107](https://github.com/HimanshuHD/papertrail-reader/issues/107).
Next incremental release: **v2.1.0** (minor), startup loading and delivery validation.
Release date and final Roadmap 3 version: not committed.

## Baseline

v2.0.0 is released and Roadmap 2 is closed.

Remaining #16 performance/reliability measurements were transferred to this roadmap's later phase; they are not marked completed.

Wiki publication/tracking migration #146 and the earlier release-only Browser E2E gate #129 are completed. #130 owns the remaining acceptance of that gate with the staging model.

Staging implementation #170, browser corrections #172 and channel-URL reporting #174 are merged. Stable staging and manual preview #173 are accepted. Cleanup run 38363760524 succeeded and preview #173 is retired.

Production still uses the previous main workflow set. Branch protections, main activation and final recovery/rollback/isolation acceptance remain open; staging success alone does not complete #130/#44.

## Goals

1. Establish dependable staging-to-production delivery.
2. Add a polished, accessible startup-loading experience.
3. Add isolated multi-document reading.
4. Improve developer diagnostics and record performance budgets.

## Milestones

| Milestone                                                                                                                                | Scope                                                                    | Issues                |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------ | --------------------- |
| [Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7)                                                               | Broader web delivery coordination and remaining versioned-release policy | #26, #32              |
| [Startup loading and delivery validation](https://github.com/HimanshuHD/papertrail-reader/milestone/10) | Startup screen and real v2.1.0 staging-to-production/recovery acceptance | #171, #130, #44, #175 |
| [Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8)                                               | Independent tabs, session restoration, split view and export             | #17, #18              |
| [Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9)                                               | Developer diagnostics and measured performance/reliability evidence      | #167, #16             |

The new milestone's issue membership is planned, not yet applied: #130/#44 currently remain in milestone 7; #171/#175 are unassigned until owner milestone creation. Replace the pending milestone entry with its actual URL and assign the issues after creation. No milestone number is assumed.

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

#171 remains new until implementation starts. #130 stays in progress. #44's previous deferred acceptance is carried into this increment; update its status when live validation starts.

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

No artificial loader delay or fabricated progress percentage is required. The loading screen reflects actual initialization and must not hide actionable failures. Existing library/document-local loaders retain their own lifecycle.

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
- Closed PR edits skip candidate jobs; automatic preview cleanup requires the activated default-branch workflow.
- During bootstrap use the new publisher from staging; avoid the legacy main publisher.

Implement one progressive increment/branch at a time. Minor presentation cleanup to workflow job routing is optional and is not a substitute for acceptance.

## Boundaries

Desktop/Tauri #4/#23/#27 remains deferred.
No cloud sync or release-date commitment is included.
v2.1.0 is an incremental release, not completion of all Roadmap 3 milestones.

## Roadmap completion

Required increments are accepted and merged, release evidence is retained, production identity is verified, and issues/milestones are reconciled.

Transferred or deferred work remains explicitly tracked.
