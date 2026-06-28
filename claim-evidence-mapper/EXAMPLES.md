# Examples

These examples show how to use `claim-evidence-mapper` for result-stage claim downgrade review.

## Example: Results Without Ablation

Input:
The user provides a main comparison table showing improved accuracy, but no ablation study.

Detected input type:
experiment results / claim-evidence mapping

Selected skill:
claim-evidence-mapper

Expected judgment:
Overall performance claim may be partially supported if baselines and metrics are valid. Module contribution claim is not supported without ablation.

Required downgrade:
Do not write “the proposed module is effective.” Use “the full model improves performance in the evaluated setting,” if the table supports it.

## Example: Qualitative Visualization Only

Input:
The user provides attention heatmaps and wants to claim improved grounding.

Detected input type:
qualitative evidence / claim-evidence mapping

Selected skill:
claim-evidence-mapper

Expected judgment:
Visualization can support interpretability discussion, but cannot alone prove performance improvement or grounding effectiveness.

Required downgrade:
Use “the visualization suggests that the model attends to task-relevant regions,” not “the model achieves better grounding.”
