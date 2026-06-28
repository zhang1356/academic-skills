---
name: cs-paper-pipeline
description: Orchestrates computer-science paper writing from existing research materials by routing outline, related work, method, experiments, figures, LaTeX, review, and revision steps.
---

# CS Paper Pipeline

Use this skill when the research idea, method, experiments, or evidence are ready to be organized into a computer-science paper.

## Role

This skill handles the writing stage of the research chain:

写成论文

It is the writing subchain used by `cs-paper-orchestrator`.

## Writing Subchain

Use the following internal writing chain:

| Stage | Goal | Preferred Skill | Backup Skill |
|---|---|---|---|
| 0. Task intake | Identify topic, venue, paper type, language, materials | `superpowers` / workflow skill | none |
| 1. Research definition | Define research question, problem statement, contribution | `academic-research-skills` | `PaperSpine` |
| 2. Literature search | Find related work, recent papers, classic baselines | `academic-research-skills` | `agent-reach` |
| 3. Literature screening | Classify papers, methods, datasets, metrics, limitations | `nature-skills` | `PaperSpine` |
| 4. Related Work | Organize related work by research thread | `nature-skills` | `paperjury` |
| 5. Method design | Describe model, system architecture, algorithm, formulas | `academic-research-skills` | `PaperSpine` |
| 6. Experiment design | Define datasets, baselines, ablations, metrics | `academic-research-skills` | `paperjury` |
| 7. Figure planning | Plan architecture, pipeline, ablation, result figures | `scientific-figure-skill` | `nature-skills` |
| 8. Draft writing | Write abstract, introduction, method, experiment, conclusion | `PaperSpine` | `nature-skills` |
| 9. LaTeX integration | Insert sections, citations, figures, tables, formulas | LaTeX skill if available | `PaperSpine` |
| 10. Self-review | Check novelty, logic, evidence, citation completeness | `paperjury` | `nature-skills` |
| 11. Language polishing | Polish academic English or Chinese expression | `humanizer-zh` / `nature-skills` | `PaperSpine` |
| 12. Compile and revise | Compile PDF, fix LaTeX errors, add missing figures/citations | LaTeX skill | `superpowers` |
| 13. Submission check | Check references, figures, contribution, formatting | `paperjury` | `nature-skills` |

## Flexible Entry Rule

Do not force the user to start from Stage 0.

If the user provides:

- draft: start from self-review or language polishing
- LaTeX project: start from LaTeX integration
- experiment results: start from experiment section and figure planning
- technical report: start from research definition and draft writing
- PPT: start from structure extraction and figure planning
- reviewer comments: start from revision planning
- only abstract: start from research definition

## Output

Depending on the task, output:

- paper outline
- section draft
- related work structure
- method section plan
- experiment section plan
- figure/table plan
- LaTeX integration plan
- review checklist
- revision plan

## Integrity Rules

Never fabricate:

- experimental results
- citations
- DOI
- dataset
- baseline performance
- implementation details

Use placeholders when information is missing:

- `PLACEHOLDER`
- `NEEDS_EXPERIMENT`
- `NEEDS_CITATION`
- `NEEDS_USER_DATA`

## Handoff

After draft writing, hand off to:

`paperjury`

For revision, cooperate with:

`paperjury`
