# Phase 2: Repeated stratified k-fold cross-validation
5-fold CV repeated 5 times over the full 206-graph dataset (25 independent train/test folds). The GAT is retrained from scratch on each fold's training portion (same architecture/hyperparameters as the main run) and evaluated, alongside the homoplasy-count baseline (cutoff >= 3), on that fold's held-out portion. Master seed = 42; per-fold sub-seeds are deterministically derived from it.

## Mean +/- 95% CI across folds
| Method | Accuracy (mean [95% CI]) | F1 (mean [95% CI]) | Sensitivity | Specificity | n folds |
|---|---|---|---|---|---|
| GAT | 0.750 [0.715, 0.785] | 0.557 [0.462, 0.652] | 0.504 | 0.890 | 25 |
| Homoplasy baseline | 0.588 [0.564, 0.611] | 0.582 [0.560, 0.603] | 0.787 | 0.474 | 25 |

Per-fold standard deviation -- GAT: accuracy SD=0.085, F1 SD=0.230 (fold-to-fold instability; 4 of 25 folds had F1 < 0.3, including at least one fold where the GAT collapsed to predicting the majority class only). Homoplasy baseline: accuracy SD=0.057, F1 SD=0.052 -- the baseline is far more stable fold-to-fold than the GAT.

## Paired Wilcoxon signed-rank test (GAT vs. baseline, per-fold)
- Accuracy: statistic = 3.500, p = 0.0000
- F1: statistic = 161.000, p = 0.9789

## IMPORTANT: accuracy and F1 disagree here -- flagging, not smoothing over
- **Accuracy** is significantly higher for the GAT across folds (Wilcoxon p = 0.0000). This is driven almost entirely by specificity: mean specificity is 0.89 (GAT) vs 0.47 (baseline), while mean sensitivity is reversed -- 0.50 (GAT) vs 0.79 (baseline). Since the dataset is imbalanced (131 negative / 75 positive, ~64%/36%), accuracy rewards the GAT's conservative, high-specificity behaviour and does not by itself indicate better detection of true positive-selection sites.
- **F1** (the metric that weighs the minority positive class, i.e. the class actually being screened for) shows **no** significant difference (Wilcoxon p = 0.9789), consistent with the single 42-sample test-split McNemar result reported above (p = 0.45).
- This is a genuine, unresolved tension in the data, not a reporting error: which metric is the right headline number is a scientific judgement call. If the manuscript's claim of 'no significant improvement' is meant to rest on F1 (appropriate given the class imbalance and that the scientific target is the minority positive-selection class), the CV result supports it. If it is meant to rest on accuracy, the CV result contradicts it and the abstract sentence should be revised or scoped to F1 specifically.

## Numbers for the manuscript (CV robustness check)
> Across 25 folds of repeated 5-fold stratified cross-validation (5 repeats) over the full dataset (n = 206), the GAT achieved a mean accuracy of 0.75 (95% CI [0.71, 0.78]; F1 = 0.56), compared with 0.59 (95% CI [0.56, 0.61]; F1 = 0.58) for the homoplasy-count baseline. A paired Wilcoxon signed-rank test across folds found a significant difference in accuracy (p = 0.00, favouring the GAT's higher specificity) but no significant difference in F1 (p = 0.98), the latter consistent with the single-split McNemar result.

## Software versions
- numpy 2.2.4
- pandas 2.2.3
- scikit-learn 1.6.1
- scipy 1.15.2
- matplotlib 3.10.1
- torch 2.6.0+cu118
- torch_geometric 2.6.1
- master seed: 42 | n_splits: 5 | n_repeats: 5
