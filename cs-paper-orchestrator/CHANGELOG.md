# cs-paper-orchestrator Changelog

## v1.3 - 2026-06-28

### Added
- Added `LITERATURE_MATRIX_MODE` for multiple-paper comparison, Related Work preparation, literature matrix generation, SOTA comparison, and research gap extraction.
- Enhanced experiment validation routing for idea / method proposal / module addition / loss function proposal.
- Added Minimum Publishable Experiment Loop requirements through `experiment-validation-pipeline`.
- Added result-stage claim downgrade routing through `claim-evidence-mapper`.

### Changed
- Literature matrix tasks now route to existing `academic-research-skills` instead of creating a new `literature-matrix-builder`.
- Novelty verdict remains under `research-novelty-checker`.
- Strong paper claims must pass evidence mapping before Results/Discussion writing.

### Validation
- `SKILL.md` count remained 87.
- No new skill was created.
- `quick_validate.py` passed for modified skills.
- Smoke tests passed for:
  - Literature matrix routing
  - Novelty check routing
  - Experiment validation routing
  - Claim-evidence downgrade routing
