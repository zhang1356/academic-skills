---
name: experiment-validation-pipeline
description: Designs and audits experiments for computer-science papers by connecting claims to datasets, baselines, metrics, ablations, sensitivity tests, and validation risks.
---

# Experiment Validation Pipeline

Use this skill when the user needs to design or audit experiments for a computer-science paper.

## Role

This skill handles the fourth stage of the research chain:

设计实验

It ensures that the proposed research idea can be validated.

## Inputs

Possible inputs:

- method proposal
- improvement idea
- novelty verdict
- existing experiment plan
- experiment results
- baseline list
- dataset list

## Tasks

1. Extract claims:
   - performance claim
   - efficiency claim
   - robustness claim
   - generalization claim
   - interpretability claim
   - scalability claim

2. Define evaluation questions:
   - Does the method outperform baselines?
   - Which module contributes most?
   - Does it generalize?
   - Is it robust?
   - Is it efficient?

3. Design experiments:
   - main comparison
   - ablation study
   - sensitivity analysis
   - efficiency analysis
   - robustness analysis
   - qualitative analysis

4. Specify:
   - datasets
   - baselines
   - metrics
   - implementation fairness
   - repeated runs if needed
   - missing prerequisites

## Minimum Publishable Experiment Loop

Start the minimum experiment loop when the input is any of:

- idea
- method proposal
- model architecture
- algorithm improvement
- loss function proposal
- module addition
- 论文创新点
- 方法改进
- 实验方案

The goal is to identify the smallest experiment set that can support paper claims without overstating evidence.

Always output:

1. Normalized research claim
2. Target task and dataset assumptions
3. Minimum viable experiment set
4. Claim-to-experiment mapping
5. Required baselines
6. Required ablations
7. Sensitivity analysis
8. Robustness / generalization check
9. Efficiency / complexity check
10. Qualitative analysis
11. Failure case analysis
12. Missing evidence
13. Risk of overclaiming
14. Recommended next stage

### Minimum viable experiment set

| Experiment Type | Required? | Purpose | Supports Which Claim | Required Inputs | Expected Evidence | Missing Risk If Absent |
|---|---:|---|---|---|---|---|
| Main comparison | Yes | Compare with existing methods | Overall effectiveness | dataset, baselines, metrics | performance table | Cannot claim superiority |
| Ablation study | Yes | Verify each proposed module | module effectiveness | remove/replace module variants | ablation table | Cannot claim module contribution |
| Loss/component analysis | Conditional | Verify proposed loss or constraint | training objective effectiveness | loss variants | comparison table/curve | Cannot claim loss is useful |
| Sensitivity analysis | Recommended | Test hyperparameter stability | stable design choice | key hyperparameters | curve/table | Cannot justify chosen values |
| Robustness/generalization | Recommended | Test across data/domain/noise | robustness/generalization | extra split/dataset/noise setting | table | Cannot claim robustness |
| Efficiency analysis | Conditional | Test cost and deployability | efficiency/practicality | params, FLOPs, latency, memory | cost table | Cannot claim efficient |
| Qualitative analysis | Recommended | Explain behavior visually or with cases | interpretability | examples, visualizations | case figure | Weak explanation of why it works |
| Failure case analysis | Recommended | Identify limitations | honest limitation | failed examples | error cases | Limitations section is weak |

### Claim downgrade rules

- If there is no main comparison, do not claim `outperforms`, `superior`, `state-of-the-art`, or `best`.
- If there is no ablation study, do not claim a proposed module is effective.
- If there is no loss/component analysis, do not claim the loss function or constraint is responsible for improvement.
- If there is no sensitivity analysis, do not claim the method is insensitive to hyperparameters.
- If there is no robustness/generalization experiment, do not claim robustness or generalization.
- If there is no efficiency analysis, do not claim lightweight, efficient, fast, or deployable.
- If only qualitative examples exist, use `suggests` or `indicates`, not `proves`.
- If evidence is missing, mark the claim as `UNSUPPORTED` or `NEEDS_EXPERIMENT`.

### Common computer-science experiment types

Recognize the task family before designing experiments:

- classification
- detection
- segmentation
- retrieval
- recommendation
- question answering
- multi-modal learning
- NLP generation
- time series
- graph learning
- reinforcement learning
- software engineering

For each task family, require suitable:

- dataset
- metric
- baseline
- split protocol
- statistical comparison if applicable

### Integrity rules

- Do not fabricate experiment results, tables, figures, metrics, datasets, baselines, or statistical significance.
- If an experiment has not been run, mark it as `PROPOSED`, not `COMPLETED`.
- If a dataset or metric is assumed but not provided, mark it as `ASSUMED`.
- If a claim cannot be supported by the proposed experiments, mark it as `OVERCLAIM_RISK`.
- Distinguish required experiments from optional strengthening experiments.
- Do not recommend writing strong paper claims before evidence exists.

## Output

Always output:

- experiment protocol
- experiment matrix
- baseline table
- metric table
- ablation plan
- missing experiment list
- fairness and validity risks
- next stage recommendation

## Handoff

Hand off to:

`claim-evidence-mapper`

## Integrity Rules

Never fabricate numeric results.

If results are missing, use:

- `RESULT_PLACEHOLDER`
- `NEEDS_EXPERIMENT`
- `NEEDS_BASELINE`
- `NEEDS_DATA`
