# Routing Rules

Before selecting a downstream skill, detect the user's current input type and current progress state.

## Input Types

Possible input types:

- base paper PDF
- paper title or abstract
- reproduction report
- paper reading notes
- improvement idea
- novelty-search result
- experiment plan
- experiment result
- claim-evidence table
- manuscript draft
- Word manuscript
- PDF manuscript
- LaTeX project
- reviewer comments
- code repository
- technical report
- PPT or presentation

## Initial Routing Rules

### Base paper only

If the user provides only a base paper, route to:

`REPRODUCTION` → `paper-reproduction-pipeline`

Goal:

- understand the original paper
- extract task, method, dataset, metric, baseline, contribution
- judge whether reproduction or improvement is feasible

### Paper title or abstract only

If the user provides only a title or abstract, route to:

`REPRODUCTION`

But mark details as `NEEDS_SEARCH` or `NEEDS_USER_DATA` if the full paper is required.

### Reproduction report or reading notes exist

If the user provides a reproduction report or paper-reading notes, route to:

`IMPROVEMENT` → `paper-improvement-pipeline`

Skip reproduction unless the report is incomplete or unreliable.

### Improvement idea exists

If the user already has an improvement idea, route to:

`NOVELTY_CHECK` → `research-novelty-checker`

Do not directly enter paper writing before novelty is checked.

If the user's primary question is whether the idea can support paper claims or which experiments are required, use the experiment validation routing below instead of novelty checking.

### Experiment validation routing

If the user provides an idea, model architecture, module addition, algorithm improvement, loss function, or method proposal and asks whether it can support a paper, route to:

`EXPERIMENT_VALIDATION` → `experiment-validation-pipeline`

Before writing strong claims, require:

- minimum viable experiment set
- claim-to-experiment mapping
- baseline and ablation plan
- missing evidence list

Do not route directly to `cs-paper-pipeline` unless experiment evidence or a clear experiment plan exists.

### Novelty already checked

If novelty is already checked and viable, route to:

`EXPERIMENT_VALIDATION` → `experiment-validation-pipeline`

### Experiment plan exists

If the user provides an experiment plan, route to:

`EXPERIMENT_VALIDATION`

Use audit mode rather than generating a new experiment plan from scratch.

### Experiment results exist

If the user provides experiment results, route to:

`CLAIM_EVIDENCE_MAPPING` → `claim-evidence-mapper`

Goal:

- map each claim to evidence
- identify missing experiments
- decide whether writing can begin

### Result-stage claim-evidence routing

If the user provides experiment results, tables, figures, ablation results, visualizations, failure cases, or a Results section draft and asks whether the claims are supported, route to:

`CLAIM_EVIDENCE_MAPPING` → `claim-evidence-mapper`

Before drafting or polishing Results/Discussion, require:

- extracted claims
- available evidence inventory
- claim-to-evidence mapping
- evidence strength grading
- unsupported claim detection
- downgrade recommendations

Do not route directly to `cs-paper-pipeline` if strong claims have not been evidence-checked.

### Manuscript draft exists

If the user provides a manuscript draft, route to:

`CLAIM_EVIDENCE_MAPPING` → `claim-evidence-mapper`

Then proceed to:

`REVIEW` → `paperjury`

Do not restart from reproduction unless the draft lacks basic research context.

### LaTeX project exists

If the user provides a LaTeX project, route to:

`CLAIM_EVIDENCE_MAPPING`

Then proceed to:

`PAPER_WRITING` using the LaTeX integration part of `cs-paper-pipeline`.

### Reviewer comments exist

If the user provides reviewer comments, route to:

`REVISION` → `paperjury` + `cs-paper-pipeline`

Do not restart the whole chain.

### Code repository exists

If the user provides code and wants to write a paper, route to:

`PAPER_WRITING` through `cs-paper-pipeline`

But use code/repository analysis skills such as `superpowers` if needed.

If the user wants to improve a paper based on code, route to:

`REPRODUCTION` or `IMPROVEMENT` depending on whether the base paper has already been understood.

### Technical report or PPT exists

If the user provides a technical report or PPT and wants to turn it into a paper, route to:

`PAPER_WRITING` → `cs-paper-pipeline`

Use the writing subchain selectively:

- task initialization
- research question definition
- method design
- figure planning
- draft construction
- review

### Literature Review / Related Work / Literature Matrix Routing

Use `LITERATURE_MATRIX_MODE` as a routing mode, not as a required formal state in the main research chain.

Enter `LITERATURE_MATRIX_MODE` when the user asks for any of the following task intents:

- 文献矩阵
- literature matrix
- 多篇论文对比
- 文献综述
- Related Work
- 方法分类
- dataset / metric / baseline comparison
- 研究空白提取
- SOTA 对比
- 查新前置
- 改进点候选生成
- 论文对比表
- annotated bibliography

Preferred skill:

`academic-research-skills`

Preferred internal agent:

`academic-paper/agents/literature_strategist_agent`

Optional helper skills:

- `agent-reach`: only for online retrieval of papers or source materials
- `nature-skills`: deep reading of selected papers or PDFs
- `PaperSpine`: SOTA gap map and contribution positioning
- `research-novelty-checker`: novelty checking after an improvement idea already exists
- `paperjury`: review the matrix and Related Work evidence closure

Required output for `LITERATURE_MATRIX_MODE`:

1. Source scope and search basis
2. Annotated bibliography
3. Fixed CS literature matrix

| Paper | Year/Venue | Problem/Task | Method Category | Core Method | Dataset(s) | Metric(s) | Baseline(s) | Key Result/Claim | Strengths | Limitations | Gap Exposed | Related Work Role | Improvement Candidate |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|

4. Method taxonomy
5. Dataset / metric / baseline cross-table
6. Research gap summary
7. Related Work structure recommendation
8. Improvement candidate list
9. Evidence status and missing information

Integrity rules:

- Do not fabricate papers, citations, DOI, datasets, baselines, metrics, or results.
- If a field is not available from the provided source, mark it as `NOT_REPORTED`.
- If a claim requires search but search was not performed, mark it as `UNVERIFIED`.
- Distinguish source-supported conclusions from inferred synthesis.
- Do not claim novelty based only on the literature matrix.
- Novelty verdict must be handed off to `research-novelty-checker`.

Handoff rules:

- If the user wants to understand a single base paper, use `paper-reproduction-pipeline`.
- If the user provides multiple papers and asks for comparison, use `LITERATURE_MATRIX_MODE`.
- If the user wants to find limitations after matrix construction, hand off to `paper-improvement-pipeline`.
- If the user already has an improvement idea, hand off to `research-novelty-checker`.
- If the user wants to write Related Work, hand off to `cs-paper-pipeline` after matrix generation.
- If the matrix contains unsupported claims, send it to `paperjury` for evidence review.

## Routing Output

At the start of each task, output:

```text
Detected input type:
Current state:
Selected skill:
Reason:
Skipped stages:
Next expected output:
Backtracking required:
```
