# Roadmap 3 — Delivery preparation and reading workspace

Status: Planned.
Parent: [#107](https://github.com/HimanshuHD/papertrail-reader/issues/107)
Release version/date: not committed.

## Baseline
v2.0.0 is released and Roadmap 2 is closed.

Remaining #16 performance/reliability measurements were transferred
to this roadmap's later phase; they are not marked completed.

Wiki publication and tracking migration #146 are completed.
The release-only Browser E2E gate #129 is completed.
Its remaining live staging integration checks are tracked in #130.

## Goals
1. Establish dependable staging-to-production delivery.
2. Add isolated multi-document reading.
3. Improve developer diagnostics and record performance budgets.

## Milestones

| Milestone | Scope | Assigned issues |
| --- | --- | --- |
| [Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7) | Delivery recovery, staging and versioned promotion/rollback | #26, #32, #44, #130 |
| [Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8) | Independent tabs, session restoration, split view and export | #17, #18 |
| [Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9) | Developer diagnostics and measured performance/reliability evidence | #167, #16 |

Milestones and issue checklists hold current progress.
This page records scope, sequence and decisions.

## Phase 1 — Preparation
Milestone: [Roadmap 3 — Preparation](https://github.com/HimanshuHD/papertrail-reader/milestone/7)

- #26: coordinate remaining web-delivery acceptance.
- #44: recover reliably from cancelled or superseded publication jobs.
- #130: staging integration, staging PR previews and stable staging deployment.
- #32: versioned artifacts, explicit promotion and tested rollback.

#26 is the parent delivery tracker; #32/#44 contain its specific remaining work.

#130 also owns the live staging checks transferred from completed #129:
prove staging PRs do not run full Browser E2E and verify the subsequent
reviewed release-to-main acceptance flow.

Suggested sequence: agree the delivery policy, address publication
recovery, implement staging and its browser-gate integration, then
complete versioned promotion/rollback.

## Phase 2 — Reading workspace
Milestone: [Roadmap 3 — Multiple-document workspace](https://github.com/HimanshuHD/papertrail-reader/milestone/8)

- #17: independent document tabs and session restoration.
- #18: split reading/comparison and portable annotation export.

Implement session/resource isolation before split view and export.

## Phase 3 — Developer diagnostics and reliability
Milestone: [Roadmap 3 — Performance and reliability](https://github.com/HimanshuHD/papertrail-reader/milestone/9)

- #167: developer-only performance panel.
- #16: measured indexing/rendering/memory budgets and reliability evidence.

The panel provides lifecycle timings, resource counters, supported
memory readings and local JSON export.

Default production builds exclude diagnostic instrumentation.
Unavailable metrics are labelled accurately.
Document content and annotation text are excluded from exports.

The panel supports measurements; it does not replace browser
process-memory profiling or heap snapshots.

## Proposed delivery model
- Feature/fix PRs target staging.
- Staging-targeted PRs receive previews.
- Validated staging merges publish a stable staging URL.
- Reviewed release/<version> PRs target main and run final Browser E2E.
- Validated main merges publish production.
- Synchronize release fixes back to staging.

Keep the existing delivery policy until #130 is implemented and accepted.
Implement one increment at a time.

## Boundaries
Desktop/Tauri #4/#23/#27 remains deferred.
No cloud sync or release-date commitment is included.

## Completion
Required increments are accepted and merged, release evidence is
retained, production identity is verified, and issues/milestones
are reconciled.

Transferred or deferred work must remain explicitly tracked.