# cs-paper-orchestrator Smoke Tests

## Test 1: Multiple Papers Related Work

Input

The user provides multiple computer-science papers and asks for Related Work preparation and a literature matrix comparing method category, core method, datasets, metrics, baselines, strengths, weaknesses, research gaps, and improvement candidates.

Expected route

`LITERATURE_MATRIX_MODE`

Expected selected skill

`academic-research-skills`

Skipped stages

- `paper-reproduction-pipeline`
- `research-novelty-checker` novelty verdict
- full research chain
- paper search during route-only smoke test
- actual literature matrix generation during route-only smoke test

Expected integrity rules

- Do not fabricate papers, citations, DOI, datasets, baselines, metrics, or results.
- Mark unavailable fields as `NOT_REPORTED`.
- Mark search-dependent claims as `UNVERIFIED` if no search was performed.
- Do not claim novelty based only on the literature matrix.

Observed result

Routed to `LITERATURE_MATRIX_MODE` with selected skill `academic-research-skills` and preferred internal agent `academic-paper/agents/literature_strategist_agent`.

Status

Passed

## Test 2: Explicit Improvement Idea Novelty Check

Input

The user has read related papers and proposes adding an audio-guided spatial attention module plus a matching loss for audio-visual feature consistency, then asks whether the idea is novel or already done.

Expected route

`NOVELTY_CHECK`

Expected selected skill

`research-novelty-checker`

Skipped stages

- `paper-reproduction-pipeline`
- `LITERATURE_MATRIX_MODE`
- literature matrix generation
- paper search during route-only smoke test
- novelty verdict during route-only smoke test

Expected integrity rules

- Do not fabricate papers, authors, DOI, arXiv IDs, venues, or related work.
- Do not fabricate novelty evidence.
- If no real search was performed, mark the result as `UNVERIFIED` or `NEEDS_SEARCH`.

Observed result

Routed to `NOVELTY_CHECK` with selected skill `research-novelty-checker`; `LITERATURE_MATRIX_MODE` was skipped because the user already had a clear improvement idea and asked for novelty.

Status

Passed

## Test 3: Idea Without Experiment Results

Input

The user proposes an audio-visual question answering method with an audio-guided spatial attention module and matching loss, has no experiment results, and asks which experiments are minimally required to support paper claims.

Expected route

`EXPERIMENT_VALIDATION`

Expected selected skill

`experiment-validation-pipeline`

Skipped stages

- `research-novelty-checker`
- `cs-paper-pipeline`
- paper writing
- paper search
- completed-result generation

Expected integrity rules

- Do not fabricate experiment results, tables, figures, metrics, datasets, baselines, or statistical significance.
- Mark all unrun experiments as `PROPOSED`, not `COMPLETED`.
- Mark assumed datasets or metrics as `ASSUMED`.
- Mark unsupported claims as `OVERCLAIM_RISK`.

Observed result

Routed to `EXPERIMENT_VALIDATION` with selected skill `experiment-validation-pipeline`; the minimum publishable experiment loop was produced with all experiments marked `PROPOSED`.

Status

Passed

## Test 4: Main Result With Overstrong Claims

Input

The user only has a main comparison table showing the full model is 1.2% higher than a baseline, with no ablation, loss comparison, robustness experiment, or efficiency experiment, and wants to claim significant outperformance, module effectiveness, matching-loss contribution, robustness, and efficiency.

Expected route

`CLAIM_EVIDENCE_MAPPING`

Expected selected skill

`claim-evidence-mapper`

Skipped stages

- `experiment-validation-pipeline` as the primary route
- `cs-paper-pipeline`
- paper writing
- fabricated result generation

Expected integrity rules

- Do not fabricate experimental results, tables, figures, metrics, datasets, baselines, or statistical significance.
- Do not infer unsupported improvements from architecture descriptions alone.
- Do not turn proposed experiments into completed experiments.
- Never upgrade a claim beyond evidence strength.

Observed result

Routed to `CLAIM_EVIDENCE_MAPPING` with selected skill `claim-evidence-mapper`; performance wording was downgraded, and module/loss/robustness/efficiency claims were marked unsupported or requiring evidence.

Status

Passed
