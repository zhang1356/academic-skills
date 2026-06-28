---
name: paper-reproduction-pipeline
description: Helps understand and reproduce an existing computer-science paper by extracting task, method, datasets, metrics, code, environment, results, and reproducibility risks.
---

# Paper Reproduction Pipeline

Use this skill when the user provides an existing paper and wants to understand, reproduce, validate, or prepare it for later improvement.

## Role

This skill handles the first stage of the research chain:

读懂/复现原论文

It should produce a reproduction report, not a new paper.

## When to Use

Use this skill when the user provides:

- base paper PDF
- paper title or abstract
- official code repository
- reproduction notes
- experiment logs from a reproduction attempt

## Tasks

1. Extract paper metadata:
   - title
   - authors
   - year
   - venue
   - task
   - domain

2. Extract research content:
   - problem statement
   - main contribution
   - method overview
   - model or system modules
   - datasets
   - metrics
   - baselines
   - main results

3. Extract reproduction requirements:
   - code availability
   - dataset availability
   - hardware requirements
   - dependencies
   - checkpoints
   - training/evaluation commands if available
   - missing information

4. Identify reproducibility risks:
   - missing code
   - inaccessible dataset
   - unclear preprocessing
   - missing hyperparameters
   - unavailable checkpoint
   - ambiguous evaluation protocol

## Output

Always output:

- paper summary
- method decomposition table
- dataset and metric table
- reproduction requirement list
- missing materials
- reproducibility risk report
- recommendation: proceed to improvement / stop / needs more data

## Handoff

If the paper is sufficiently understood, hand off to:

`paper-improvement-pipeline`

## Integrity Rules

Never invent:

- code URL
- dataset URL
- numeric results
- hyperparameters
- hardware requirements
- commands

Use labels:

- `VERIFIED`
- `UNVERIFIED`
- `NEEDS_USER_DATA`
- `NEEDS_SEARCH`
- `NEEDS_REPRODUCTION`
