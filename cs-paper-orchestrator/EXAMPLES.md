# Examples

These examples show how to route user requests through the orchestrator.

## Example 1: Base paper only

User:

```text
我给你一篇论文，想基于它做改进。
```

Route:

```text
REPRODUCTION → paper-reproduction-pipeline
```

Expected output:

* paper summary
* task/method/dataset/metric extraction
* reproduction risks
* whether to enter improvement stage

## Example 2: User already understands the paper

User:

```text
我已经读懂这篇论文了，帮我找可改进点。
```

Route:

```text
IMPROVEMENT → paper-improvement-pipeline
```

Expected output:

* limitations
* hidden assumptions
* improvement candidates
* feasibility scoring

## Example 3: User has an idea

User:

```text
我想把原论文的模块 A 换成跨模态 Transformer，这个想法新不新？
```

Route:

```text
NOVELTY_CHECK → research-novelty-checker
```

Expected output:

* normalized idea
* search queries
* overlap analysis
* novelty verdict A/B/C/D

## Example 4: User has experiment plan

User:

```text
这是我的实验方案，你看能不能支撑论文。
```

Route:

```text
EXPERIMENT_VALIDATION → experiment-validation-pipeline
```

Expected output:

* experiment matrix
* baseline table
* metric table
* missing experiments
* fairness risks

## Example 5: User has experiment results

User:

```text
我已经有实验结果了，帮我判断能不能写论文。
```

Route:

```text
CLAIM_EVIDENCE_MAPPING → claim-evidence-mapper
```

Expected output:

* claim-evidence matrix
* supported claims
* weak claims
* missing evidence
* writing readiness

## Example 6: User has a draft

User:

```text
这是论文初稿，帮我审查和修改。
```

Route:

```text
CLAIM_EVIDENCE_MAPPING → paperjury → REVISION
```

Expected output:

* unsupported claims
* reviewer-style critique
* revision priority list
* targeted rewrite plan

## Example 7: User has reviewer comments

User:

```text
这是审稿意见，帮我返工。
```

Route:

```text
REVISION → paperjury + cs-paper-pipeline
```

Expected output:

* reviewer comment classification
* response strategy
* required experiments
* required rewriting
* revision plan

## Example 8: User wants to write paper from technical report

User:

```text
这是技术报告，帮我改成计算机科学论文。
```

Route:

```text
PAPER_WRITING → cs-paper-pipeline
```

Expected output:

* paper type
* contribution extraction
* paper outline
* figure plan
* draft sections
* review checklist

## Example: Multiple Papers to Literature Matrix

Input:
The user provides 8 papers and asks: “帮我做文献矩阵，比较方法、数据集、指标、baseline 和研究空白。”

Detected input type:
Multiple papers / literature comparison request

Routing mode:
`LITERATURE_MATRIX_MODE`

Selected skill:
`academic-research-skills`

Preferred internal agent:
`academic-paper/agents/literature_strategist_agent`

Required output:
Fixed CS literature matrix, method taxonomy, dataset / metric / baseline cross-table, research gap summary.

Next step:
If improvement candidates are found, hand off to `paper-improvement-pipeline`.

## Example: Related Work Preparation

Input:
The user asks: “根据这些论文帮我组织 Related Work。”

Detected input type:
Related Work / literature organization request

Routing mode:
`LITERATURE_MATRIX_MODE`

Selected skill:
`academic-research-skills`

Reason:
Related Work should be based on method taxonomy and evidence-supported comparison before drafting.

Next step:
After matrix generation, hand off to `cs-paper-pipeline` for Related Work drafting.

## Example: Novelty Check Preparation

Input:
The user asks: “我有一个改进想法，但想先看看相关论文都怎么做。”

Detected input type:
Pre-novelty related work comparison

Routing mode:
`LITERATURE_MATRIX_MODE`

Selected skill:
`academic-research-skills`

Next step:
After generating improvement candidates and overlap evidence, hand off to `research-novelty-checker`.
