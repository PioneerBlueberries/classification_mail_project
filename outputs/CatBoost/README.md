# CatBoost

The validation checkpoint at 140 trees reached 94.40% top-1 accuracy. On the 1,500 test emails, 1,413 first suggestions were correct (94.20%). At 90% confidence, 1,362 emails were assigned, including six mistakes. [Test metrics](test_metrics.csv) · [Confidence thresholds](confidence_thresholds.csv)

[Per-project scores](per_project_metrics.csv) · [Individual predictions](test_predictions.csv) · [Feature importance](feature_importance.csv)

## Learning curves

![Learning curves](learning_curves.png)

## Confusion matrix

Rows show the actual project and columns show the first suggestion. [Download counts](confusion_matrix.csv)

![Confusion matrix](confusion_matrix.png)
