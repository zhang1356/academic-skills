---
name: paper-improvement-pipeline
description: Identifies limitations and improvement opportunities from an existing paper, then proposes feasible research directions for new computer-science work.
---

# Paper Improvement Pipeline

Use this skill when the user wants to improve an existing paper and produce a new research direction.

## Role

This skill handles the second stage of the research chain:

找局限和改进点

It should not directly write the paper. It should produce improvement candidates.

## Inputs

Possible inputs:

- base paper
- reproduction report
- paper reading notes
- method decomposition
- experiment results
- user-proposed idea

## Tasks

1. Summarize the original paper:
   - task
   - method
   - contributions
   - datasets
   - metrics
   - results
   - stated limitations

2. Find hidden limitations:
   - weak baselines
   - missing ablations
   - narrow datasets
   - high computation cost
   - poor robustness
   - weak interpretability
   - limited generalization
   - outdated module or backbone
   - weak theoretical explanation

3. Generate improvement candidates:
   - method-level improvement
   - loss-function improvement
   - data or augmentation improvement
   - efficiency improvement
   - robustness improvement
   - interpretability improvement
   - evaluation improvement
   - application extension

4. Score each candidate:
   - novelty potential
   - feasibility
   - implementation cost
   - experiment cost
   - risk
   - expected contribution strength

## Output

Always output:

- limitation list
- improvement candidate table
- recommended main direction
- backup direction
- required experiments
- novelty risks
- next stage recommendation

## Handoff

Hand off to:

`research-novelty-checker`

## Integrity Rules

Do not claim an idea is novel before novelty checking.

Do not invent results, citations, datasets, or baselines.
