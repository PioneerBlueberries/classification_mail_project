# CatBoost + E5

The blend assigned the correct project to 1,441 of 1,500 test emails, correcting 36 CatBoost errors and introducing eight. At confidence above 90%, all 1,289 accepted assignments were correct. [Comparison with CatBoost](comparison.csv) · [Test metrics](test_metrics.csv) · [Confidence thresholds](confidence_thresholds.csv)

[Per-project metrics](per_project_metrics.csv) · [Individual predictions](test_predictions.csv) · [Experiment notebook](../../CatBoost-E5/CatBoost%20%2B%20E5.ipynb)

## Blend selection

Validation selected a 45% E5 weight by top-1 accuracy. [Validation scores by weight](validation_weights.csv)

![Validation accuracy and log loss by E5 weight](validation_weights.png)

## Confusion matrix

Rows show the actual project and columns show the first suggestion. [Download counts](confusion_matrix.csv)

![Test confusion matrix](confusion_matrix.png)
