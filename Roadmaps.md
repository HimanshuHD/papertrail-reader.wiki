# Roadmaps

| Roadmap | Status | Outcome |
| --- | --- | --- |
| [[Roadmap-1]] | Completed | First browser PDF release — v1.0.0 |
| [[Roadmap-2]] | Release delivered; reliability closure pending | PDF/EPUB library, continuity, annotations and insights — v2.0.0 |
| [[Roadmap-3]] | In progress — delivery reliability closure | Startup loading released in v2.1.0; reading workspace and developer diagnostics follow |


## Current closure
[[Roadmap-3]] — v2.1.0 is released; delivery reliability closure remains open in [Milestone 10](https://github.com/HimanshuHD/papertrail-reader/milestone/10).
#205 production and #203 staging integration/publication are accepted. #44 controlled overlap/cancellation/retry and #175 rendered draft-preview/release acceptance are completed and closed. #206 staging integration/publication is accepted. Review/merge [main activation #208](https://github.com/HimanshuHD/papertrail-reader/pull/208) after current production Browser E2E/Candidate validation passes, then verify main publication/back-sync to finish #130. Exact visual-baseline approval #193 remains separate; capture evidence is retained and no baselines were changed.

Roadmap 2 release is delivered; its remaining #16 measurements are explicitly tracked in the later Roadmap 3 phase and are not marked completed. #129 is completed.

## Next increments
Continue the remaining delivery/versioned-release requirements #26/#32, then independent document tabs #17, split view/export #18, developer diagnostics #167 and measured performance/reliability #16.
Milestones and issue checklists retain the detailed sequencing and acceptance; no new release date is committed.

## Release history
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