# State Machine

The research workflow is a state-driven chain, not a rigid linear script.

## States

1. `REPRODUCTION`
2. `IMPROVEMENT`
3. `NOVELTY_CHECK`
4. `EXPERIMENT_VALIDATION`
5. `CLAIM_EVIDENCE_MAPPING`
6. `PAPER_WRITING`
7. `REVIEW`
8. `REVISION`
9. `BACKTRACKING`
10. `DONE`

## Skill Mapping

Use the following state-to-skill mapping:

| State | Downstream Skill | Purpose |
|---|---|---|
| `REPRODUCTION` | `paper-reproduction-pipeline` | Read, understand, and reproduce the base paper |
| `IMPROVEMENT` | `paper-improvement-pipeline` | Identify limitations and improvement directions |
| `NOVELTY_CHECK` | `research-novelty-checker` | Check whether the improvement idea is novel |
| `EXPERIMENT_VALIDATION` | `experiment-validation-pipeline` | Design or audit datasets, baselines, metrics, ablations, and validation |
| `CLAIM_EVIDENCE_MAPPING` | `claim-evidence-mapper` | Map claims to experiments, citations, figures, tables, and evidence |
| `PAPER_WRITING` | `cs-paper-pipeline` | Write or organize the paper using the 0-13 writing subchain |
| `REVIEW` | `paperjury` | Simulate reviewer critique |
| `REVISION` | `paperjury` + `cs-paper-pipeline` | Plan and apply revision |
| `BACKTRACKING` | Route to earlier state | Fix missing prerequisites |
| `DONE` | None | Workflow complete |

## Main Transitions

Default transitions:

1. `REPRODUCTION` → `IMPROVEMENT`
2. `IMPROVEMENT` → `NOVELTY_CHECK`
3. `NOVELTY_CHECK` → `EXPERIMENT_VALIDATION` if novelty verdict is A or B
4. `NOVELTY_CHECK` → `IMPROVEMENT` if novelty verdict is C or D
5. `EXPERIMENT_VALIDATION` → `CLAIM_EVIDENCE_MAPPING`
6. `CLAIM_EVIDENCE_MAPPING` → `PAPER_WRITING` if evidence is sufficient
7. `CLAIM_EVIDENCE_MAPPING` → `EXPERIMENT_VALIDATION` if evidence is missing
8. `PAPER_WRITING` → `REVIEW`
9. `REVIEW` → `REVISION`
10. `REVISION` → `PAPER_WRITING` or `DONE`

## Flexible Entry Principle

The workflow supports entry from any middle state.

Do not force the user to start from `REPRODUCTION`.

Choose the shortest valid path based on the user's current material.

## State Output Contract

Every state must produce a concrete artifact.

| State | Required Output Artifact |
|---|---|
| `REPRODUCTION` | reproduction report |
| `IMPROVEMENT` | limitation list and improvement candidates |
| `NOVELTY_CHECK` | novelty verdict and overlap analysis |
| `EXPERIMENT_VALIDATION` | experiment matrix |
| `CLAIM_EVIDENCE_MAPPING` | claim-evidence matrix |
| `PAPER_WRITING` | paper outline, draft, or LaTeX-ready content |
| `REVIEW` | reviewer-style critique |
| `REVISION` | revision plan or revised draft |
| `BACKTRACKING` | missing prerequisite report |
| `DONE` | final status report |
