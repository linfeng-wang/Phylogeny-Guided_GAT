# Reviewer 3 comparison: GAT vs. homoplasy-count baseline
Held-out test set: n = 42 (15 positive, 27 negative). Baseline cutoff: parsimony/homoplasy count >= 3.

## Confusion matrices
### GAT
|               | Predicted Neg | Predicted Pos |
|---------------|---------------|---------------|
| **Actual Neg**| TN = 24         | FP = 3          |
| **Actual Pos**| FN = 5          | TP = 10         |

### Homoplasy-count baseline
|               | Predicted Neg | Predicted Pos |
|---------------|---------------|---------------|
| **Actual Neg**| TN = 16         | FP = 11          |
| **Actual Pos**| FN = 1          | TP = 14         |

## Metrics table
| Metric | GAT | Homoplasy baseline |
|---|---|---|
| Accuracy | 0.810 | 0.714 |
| Sensitivity (recall) | 0.667 | 0.933 |
| Specificity | 0.889 | 0.593 |
| Precision | 0.769 | 0.560 |
| F1 | 0.714 | 0.700 |
| AUC (hard prediction) | 0.778 | 0.763 |
| AUC (continuous score) | 0.820 | 0.636 |

## McNemar's test (paired, n = 42)
- Both correct: 24
- GAT correct / baseline wrong (discordant): 10
- Baseline correct / GAT wrong (discordant): 6
- Neither correct: 2
- Exact two-sided McNemar p-value: 0.4545
- Continuity-corrected chi-square McNemar: statistic = 0.5625, p-value = 0.4533

## Numbers for the manuscript
**Table 1 (paste-ready row values):**
- GAT: TP=10, FN=5, FP=3, TN=24; accuracy=0.81, sensitivity=0.67, specificity=0.89, precision=0.77, F1=0.71, AUC=0.82
- Homoplasy baseline (cutoff >= 3): TP=14, FN=1, FP=11, TN=16; accuracy=0.71, sensitivity=0.93, specificity=0.59, precision=0.56, F1=0.70, AUC=0.64

**Results sentence:**
> On the held-out test set (n = 42), the GAT classifier achieved an accuracy of 0.81 (F1 = 0.71, AUC = 0.82), compared with 0.71 (F1 = 0.70, AUC = 0.64) for the homoplasy-count baseline (cutoff >= 3). A paired McNemar's test on the 16 discordant predictions found no statistically significant difference between the two methods (exact two-sided p = 0.45).

**Abstract sentence:**
> Despite higher point-estimate accuracy, the GAT classifier did not significantly outperform a simple homoplasy-count baseline (McNemar's exact test, p = 0.45), indicating that phylogeny-guided attention offers no significant improvement over parsimony-based screening on this dataset.

## Software versions
- numpy 2.2.4
- pandas 2.2.3
- scikit-learn 1.6.1
- statsmodels 0.14.6
- matplotlib 3.10.1
- torch 2.6.0+cu118
- torch_geometric 2.6.1
- random seed: 42
