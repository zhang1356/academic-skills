---
name: claim-evidence-mapper
description: Maps paper claims to supporting evidence such as experiments, citations, figures, tables, algorithms, and flags unsupported claims before writing or submission.
---

# Claim Evidence Mapper

Use this skill when the user wants to check whether a research claim is supported by evidence.

## Role

This skill handles the fifth stage of the research chain:

映射 claim 和 evidence

It determines whether the work is ready to be written as a paper.

## Inputs

Possible inputs:

- method description
- experiment plan
- experiment results
- draft manuscript
- tables
- figures
- citations
- related work
- reviewer comments

## Claim Types

Classify claims as:

- `PROBLEM_CLAIM`
- `NOVELTY_CLAIM`
- `METHOD_CLAIM`
- `PERFORMANCE_CLAIM`
- `EFFICIENCY_CLAIM`
- `ROBUSTNESS_CLAIM`
- `GENERALIZATION_CLAIM`
- `INTERPRETABILITY_CLAIM`
- `RELATED_WORK_CLAIM`
- `LIMITATION_CLAIM`

## Evidence Types

Evidence can include:

- citation
- theorem
- formula
- algorithm
- table
- figure
- experiment result
- ablation result
- qualitative example
- implementation detail
- dataset description

## Tasks

1. Extract major claims.
2. Classify each claim.
3. Find current evidence.
4. Mark evidence status.
5. Identify unsupported claims.
6. Recommend fixes.

## Result-Stage Claim Downgrade Review

Start this review when the input includes:

- experiment results
- result table
- ablation table
- sensitivity result
- robustness result
- efficiency result
- qualitative figure
- attention visualization
- failure cases
- paper draft
- Results section
- claim-evidence check
- 实验结果
- 实验表格
- 消融实验
- 敏感性实验
- 鲁棒性实验
- 效率对比
- 可视化分析
- 失败案例
- 论文初稿
- 结果分析章节

Always output:

1. Extracted claims
2. Available evidence inventory
3. Claim-to-evidence mapping
4. Evidence strength grading
5. Unsupported or weakly supported claims
6. Claim downgrade recommendations
7. Safe academic wording replacements
8. Missing experiments or missing evidence
9. Figure/table reference check
10. Risk of academic overclaiming
11. Recommended revision actions
12. Next stage recommendation

### Claim-to-evidence mapping

| Claim | Evidence Type | Evidence Source | Evidence Strength | Supported? | Risk | Required Revision |
|---|---|---|---|---|---|---|
| Example claim | main result / ablation / figure / qualitative case | Table 1 / Fig. 2 / log file | strong / moderate / weak / missing | yes / partial / no | low / medium / high | keep / downgrade / remove / needs experiment |

### Evidence strength grading

- `STRONG`: supported by direct quantitative comparison with appropriate dataset, metrics, baselines, and clear improvement.
- `MODERATE`: supported by partial quantitative evidence, limited dataset, or incomplete baseline coverage.
- `WEAK`: supported only by qualitative examples, indirect observations, or insufficient comparison.
- `MISSING`: no direct evidence is provided.
- `CONFLICTING`: evidence contradicts the claim or shows unstable results.

### Claim downgrade rules

- If there is no main comparison, do not claim `outperforms`, `superior`, `state-of-the-art`, `best`, or `achieves the highest performance`.
- If improvement is small and no significance or stability evidence exists, replace strong claims with cautious wording.
- If there is no ablation study, do not claim that a proposed module is effective.
- If there is no component/loss comparison, do not claim that the proposed loss or constraint causes the improvement.
- If there is only one dataset or one split, do not claim broad generalization.
- If there is no robustness experiment, do not claim robustness.
- If there is no efficiency analysis, do not claim lightweight, efficient, fast, or deployable.
- If there are only qualitative visualizations, use `suggests`, `indicates`, or `is consistent with`, not `proves`.
- If failure cases are not analyzed, avoid claiming comprehensive reliability.
- If evidence is missing, mark the claim as `UNSUPPORTED` or `NEEDS_EVIDENCE`.

### Safe academic wording replacements

| Risky wording | Safer wording |
|---|---|
| proves | suggests / indicates |
| guarantees | is designed to / aims to |
| significantly improves | improves / shows improvement, if supported |
| achieves state-of-the-art | achieves competitive performance, unless SOTA evidence is complete |
| consistently outperforms | outperforms on the evaluated setting, if all settings support it |
| robust to noise | shows robustness under the tested noise setting |
| generalizes well | shows potential generalization on the evaluated dataset/split |
| efficient / lightweight | introduces limited overhead, only if supported by cost analysis |
| solves the problem | addresses part of the problem |
| eliminates errors | reduces certain errors observed in the evaluation |

### Experiment-to-claim rules

- Main comparison supports overall effectiveness claims.
- Ablation supports module contribution claims.
- Loss/component analysis supports objective-function contribution claims.
- Sensitivity analysis supports hyperparameter stability claims.
- Robustness/generalization experiments support robustness or cross-domain claims.
- Efficiency/complexity analysis supports cost, latency, memory, deployability, or lightweight claims.
- Qualitative visualization supports interpretability or mechanism explanation claims, but not standalone performance claims.
- Failure case analysis supports honest limitation discussion, not performance superiority.
- Human evaluation supports user-perceived quality claims if the protocol, annotator setup, and agreement or quality control are provided.
- Statistical significance supports significance or stability claims only when the test, repeated runs, and comparison target are provided.

### Integrity rules

- Do not fabricate experimental results, tables, figures, metrics, datasets, baselines, or statistical significance.
- Do not infer unsupported performance improvements from architecture descriptions alone.
- Do not turn proposed experiments into completed experiments.
- Do not cite a table or figure that does not exist in the provided material.
- If a table/figure is referenced but not provided, mark it as `MISSING_SOURCE`.
- If a claim is plausible but unsupported, mark it as `PLAUSIBLE_BUT_UNVERIFIED`.
- Distinguish direct evidence from inferred interpretation.
- Never upgrade a claim beyond the evidence strength.

## Evidence Status

Use:

- `VERIFIED`
- `WEAK_SUPPORT`
- `UNSUPPORTED`
- `UNVERIFIED_CITATION`
- `NEEDS_EXPERIMENT`
- `NEEDS_CITATION`
- `NEEDS_CLARIFICATION`
- `NEEDS_EVIDENCE`
- `MISSING_SOURCE`
- `PLAUSIBLE_BUT_UNVERIFIED`
- `CONFLICTING`

## Output

Always output a claim-evidence matrix:

- claim
- claim type
- location
- required evidence
- current evidence
- evidence status
- risk level
- recommended fix

## Handoff

If evidence is sufficient, hand off to:

`cs-paper-pipeline`

If evidence is missing, backtrack to:

`experiment-validation-pipeline`

## Integrity Rules

Do not strengthen unsupported claims.

Do not fabricate citations, results, figures, or tables.
