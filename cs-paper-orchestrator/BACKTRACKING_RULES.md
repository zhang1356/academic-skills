# Backtracking Rules

Backtracking is required when a downstream stage reveals missing prerequisites, weak evidence, or invalid assumptions.

## General Principle

Do not continue forward if the current state lacks the evidence required by the next state.

Backtrack only to the minimum necessary earlier stage.

## Backtracking Conditions

### Reproduction failure

If reproduction fails or the base paper cannot be understood:

Route to:

`REPRODUCTION`

Or stop and recommend choosing another base paper.

Reasons may include:

- missing code
- inaccessible dataset
- unclear method
- missing hyperparameters
- unverified results
- unsupported baseline

### No actionable limitation

If no actionable limitation is found:

Route to:

`IMPROVEMENT`

Possible actions:

- re-read the base paper
- inspect method assumptions
- inspect experiment gaps
- inspect stated limitations
- compare with follow-up work

### Weak novelty

If novelty verdict is C or D:

Route to:

`IMPROVEMENT`

Do not enter experiment design or paper writing.

### Experiment cannot support claim

If experiment design cannot support the proposed claim:

Route to:

`EXPERIMENT_VALIDATION`

Possible fixes:

- add baseline
- add dataset
- add ablation
- add sensitivity analysis
- add robustness analysis
- reduce claim strength

### Evidence missing

If claims lack evidence:

Route to:

`EXPERIMENT_VALIDATION`

Or if the missing evidence is a citation:

Route to:

`NOVELTY_CHECK` or literature search inside `cs-paper-pipeline`.

### Unverifiable citations

If citations are suspicious or unverifiable:

Route to:

`NOVELTY_CHECK`

Or mark as:

`UNVERIFIED` / `NEEDS_SEARCH`

### Incoherent manuscript argument

If the paper argument is incoherent:

Route to:

`PAPER_WRITING`

Use `cs-paper-pipeline` to restructure:

- title
- abstract
- introduction
- related work
- method
- experiments
- conclusion

### Weak reviewer verdict

If reviewer critique shows weak contribution:

Route to:

`IMPROVEMENT`

If reviewer critique shows weak experiments:

Route to:

`EXPERIMENT_VALIDATION`

If reviewer critique shows unsupported claims:

Route to:

`CLAIM_EVIDENCE_MAPPING`

If reviewer critique is mostly writing-level:

Route to:

`PAPER_WRITING`

## Backtracking Output

When backtracking, output:

```text
Backtracking reason:
Current failed state:
Required earlier state:
Selected skill:
Missing prerequisite:
Recommended fix:
Can proceed after fix:
```

## Stop Conditions

Stop instead of backtracking when:

* the user only requested a single-stage audit
* the base paper is not suitable for improvement
* required data or code is unavailable and cannot be substituted
* the idea is clearly duplicate and no differentiation path exists
* the user asks not to continue
