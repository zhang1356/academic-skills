# Examples

These examples show how to use `experiment-validation-pipeline` to form a minimum publishable experiment loop.

## Example: Audio-Visual QA Method Proposal

Input:
The user proposes adding an audio-guided spatial attention module and a matching loss to an audio-visual question answering model.

Detected input type:
method proposal / module addition / loss constraint

Selected skill:
experiment-validation-pipeline

Required output:
minimum viable experiment set, claim-to-experiment mapping, ablation requirements, baseline requirements, sensitivity analysis, qualitative attention visualization, failure cases.

Key warning:
Do not claim the module improves grounding unless ablation and visualization support it.

## Example: Idea Without Results

Input:
The user has a new model idea but no experiments yet.

Detected input type:
idea without evidence

Selected skill:
experiment-validation-pipeline

Required output:
proposed experiment plan only.

Integrity rule:
All results must be marked as `PROPOSED`; no performance claims are allowed.
