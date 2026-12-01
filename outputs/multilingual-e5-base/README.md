# Multilingual E5 + project signals

I evaluated the mail–project scorer on 1,500 held-out synthetic emails using the weights from iteration 4. It ranked the correct project first for **1,337 emails (89.13%)** and in the top three for **1,421 (94.73%)**. Test log loss was **0.4157**. Ranking cards by E5 cosine similarity alone gave 56.40% top-1 and 69.87% top-3 accuracy. [Full hybrid test metrics](test_metrics.csv) · [Metrics for each project](per_project_metrics.csv)

| Minimum confidence | Assigned | Deferred | Wrong assignments | Coverage | Log loss on assigned emails |
|---|---:|---:|---:|---:|---:|
| 80% | 1,058 | 442 | 0 | 70.53% | 0.0375 |
| 90% | 920 | 580 | 0 | 61.33% | 0.0190 |

These counts apply to the synthetic test set. [Threshold results](confidence_thresholds.csv) · [Try another threshold](../../multilingual-e5-base/E5%20-%20Confidence%20threshold.ipynb)

## Training and validation

![Training and validation log loss, accuracy and macro precision with the selected iteration marked](learning_curves.png)

## Which projects were confused?

Rows are actual projects and columns are first suggestions. For example, eight Press Watch emails were assigned to Forge Book. The CSV includes all 30 project names and IDs. [Download matrix counts](confusion_matrix.csv)

![Confusion matrix for the 1,500 E5 hybrid test predictions](confusion_matrix.png)

[Open the original notebook](../../multilingual-e5-base/Mail%20to%20Project%20-%20Multilingual%20E5.ipynb)
