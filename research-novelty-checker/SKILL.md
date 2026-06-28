---
name: research-novelty-checker
description: Checks whether a proposed research idea or paper improvement is novel by comparing it with related work, follow-up papers, and competing methods.
---

# Research Novelty Checker

Use this skill when the user has a research idea or improvement candidate and wants to know whether it is new enough to pursue.

## Role

This skill handles the third stage of the research chain:

查新颖性

It verifies novelty before experiment design and paper writing.

## Inputs

Possible inputs:

- improvement idea
- method proposal
- base paper
- related work list
- keywords
- reproduction report
- user notes

## Tasks

1. Normalize the idea:
   - task
   - target limitation
   - proposed mechanism
   - method category
   - dataset or domain
   - expected contribution

2. Generate search queries:
   - exact keyword queries
   - synonym queries
   - task + method queries
   - base paper follow-up queries
   - recent survey queries

3. Compare with related work:
   - same task?
   - same method?
   - same dataset?
   - same limitation?
   - same contribution?
   - same validation?

4. Assign novelty verdict:
   - `A`: likely novel and worth pursuing
   - `B`: partially explored but differentiable
   - `C`: weak novelty, needs reframing
   - `D`: likely duplicate, not recommended

## Output

Always output:

- normalized idea
- search queries
- related-work comparison table
- overlap analysis
- novelty verdict
- differentiation strategy
- next stage recommendation

## Handoff

If verdict is `A` or `B`, hand off to:

`experiment-validation-pipeline`

If verdict is `C` or `D`, backtrack to:

`paper-improvement-pipeline`

## Integrity Rules

Never fabricate:

- paper titles
- authors
- DOI
- arXiv ID
- citation counts
- venue
- novelty evidence

If no actual search was performed, mark novelty as `UNVERIFIED` or `NEEDS_SEARCH`.
