# Roadmap 3 — Delivery preparation and reading workspace

Status: Planned.
Parent: [#107](https://github.com/HimanshuHD/papertrail-reader/issues/107)
Release version/date: not committed.


## Baseline
v2.0.0 is released. Roadmap 2 #16 measurement acceptance remains separately tracked.


## Goals
1. Establish dependable staging-to-production delivery.
2. Add isolated multi-document reading.
3. Improve developer diagnostics and record performance budgets.

## Progressive increments
| Phase | Scope | Issues |
| --- | --- | --- |
| Preparation | Wiki publication and ownership | #146 |
| Preparation | Delivery recovery, versioned promotion and rollback | #26, #32, #44 |
| Preparation | Staging integration, PR previews and stable staging URL | #130 |
| Preparation | Formal staging/release browser-gate acceptance | #129 |
| Developer tooling | Developer-only performance panel | #167 |
| Workspace | Independent document tabs and session restoration | #17 |
| Workspace | Split view and portable annotation export | #18 |

## Phase 1 — Preparation
Proposed milestone: Roadmap 3 — Preparation.

- #146: publish Wiki pages and verify navigation.
- #26: coordinate remaining web-delivery acceptance.
- #44: recover reliably from cancelled or superseded publication jobs.
- #130: staging integration, staging PR previews and stable staging deployment.
- #129: verify release-only Browser E2E with actual staging integration.
- #32: versioned artifacts, explicit promotion and tested rollback.

Suggested sequence: agree the delivery policy, address publication recovery, implement staging and its browser gate, then complete versioned promotion/rollback.

#26 is the parent delivery tracker; #32/#44 contain its specific remaining work.

## Phase 2 — Reading workspace
Proposed milestone: Roadmap 3 — Multiple-document workspace.

- #17: independent document tabs and session restoration.
- #18: split reading/comparison and portable annotation export.

Implement session/resource isolation before split view and export.

## Phase 3 — Developer diagnostics and reliability
Proposed milestone: Roadmap 3 — Performance and reliability.

- #167: developer-only performance panel.
- #16: measured indexing/rendering/memory budgets and reliability evidence.

The panel provides lifecycle timings, resource counters, supported memory readings and local JSON export.
Default production builds exclude diagnostic instrumentation.
Unavailable metrics are labelled accurately.
Document content and annotation text are excluded from diagnostic exports.

The panel supports measurements; it does not replace browser process-memory profiling or heap snapshots.

## Proposed delivery model
- Feature/fix PRs target staging.
- Staging-targeted PRs receive previews.
- Validated staging merges publish a stable staging URL.
- Reviewed release/<version> PRs target main and run final Browser E2E.
- Validated main merges publish production.
- Synchronize release fixes back to staging.

Keep the existing delivery policy until #130 is implemented and accepted.

## Boundaries
Desktop/Tauri #4/#23/#27 remains deferred.
No cloud sync or release-date commitment is included.

## Completion
Required increments are accepted and merged, release evidence is retained, production identity is verified, and issues/milestones are reconciled.