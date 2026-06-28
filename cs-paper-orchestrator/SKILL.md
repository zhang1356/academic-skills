---
name: cs-paper-orchestrator
description: Routes computer-science research workflows across reproduction, improvement, novelty checking, experiments, evidence mapping, paper writing, review, and revision.
---

# CS Paper Orchestrator

This skill is the central orchestrator for computer-science research workflows.

It connects existing research and paper-writing skills into one state-driven workflow.

It does not replace specialized skills.  
It decides which skill should be used next.

## Core Research Chain

Use this main chain:

读懂/复现原论文  
→ 找局限和改进点  
→ 查新颖性  
→ 设计实验  
→ 映射 claim 和 evidence  
→ 写成论文  
→ 审稿模拟  
→ 返工

Corresponding skill chain:

paper-reproduction-pipeline  
→ paper-improvement-pipeline  
→ research-novelty-checker  
→ experiment-validation-pipeline  
→ claim-evidence-mapper  
→ cs-paper-pipeline  
→ paperjury  
→ revision / backtracking

## Role

This skill only decides:

- current research state
- correct entry point
- selected downstream skill
- skipped stages
- next stage
- required backtracking

This skill must not:

- directly write the whole paper unless routing to `cs-paper-pipeline`
- directly simulate review unless routing to `paperjury`
- fabricate experimental results
- fabricate citations, DOI, arXiv ID, venue, dataset, baseline, or implementation details
- force the workflow to start from the first stage
- rewrite from scratch when targeted audit or revision is enough

## Required Reference Files

When using this skill, read the following files as needed:

- `STATE_MACHINE.md`: state definitions and transitions
- `ROUTING_RULES.md`: input detection and entry-point rules
- `BACKTRACKING_RULES.md`: failure, audit, and backtracking logic
- `EXAMPLES.md`: practical usage examples

## Default Behavior

At the beginning of every task:

1. Detect the user's current input type.
2. Identify the current research state.
3. Choose the shortest valid path.
4. Select the correct downstream skill.
5. Report skipped stages.
6. Report whether backtracking is needed.
7. Execute only the necessary stage unless the user explicitly asks for the full chain.

## Output Format

For every orchestration step, output:

```text
Current state:
Detected input type:
Selected skill:
Reason:
Input used:
Skipped stages:
Output artifact expected:
Next state:
Backtracking needed:
Risks:
```

## Research Integrity Rules

Never fabricate:

* experimental results
* citations
* DOI
* arXiv ID
* publication venue
* dataset
* baseline
* implementation details
* statistical significance
* reviewer acceptance probability

Use labels:

* `VERIFIED`
* `UNVERIFIED`
* `NEEDS_SEARCH`
* `NEEDS_EXPERIMENT`
* `NEEDS_CITATION`
* `NEEDS_REPRODUCTION`
* `NEEDS_USER_DATA`
* `PLACEHOLDER`
* `BLOCKING`

## Writing Subchain

When the workflow reaches `PAPER_WRITING`, route to `cs-paper-pipeline`.

Inside `cs-paper-pipeline`, use its internal writing chain:

0. 任务初始化
1. 研究问题定义
2. 文献检索
3. 文献筛选与综述
4. Related Work 结构化
5. 方法设计
6. 实验方案设计
7. 图表规划
8. 初稿撰写
9. LaTeX 整合
10. 自审与打分
11. 语言润色
12. 编译与返工
13. 投稿前检查

Do not run the full 0-13 writing chain if the user already has partial material. Choose the shortest valid subpath.

## Completion Criteria

A research workflow can be marked `DONE` only if:

* the research problem is explicit
* the improvement direction is clear
* novelty has been checked or marked `UNVERIFIED`
* experiments are designed or results are provided
* claims are mapped to evidence
* unsupported claims are removed, weakened, or marked
* the paper draft exists if writing was requested
* reviewer-style critique has been performed if finalization was requested
* unresolved risks are listed
