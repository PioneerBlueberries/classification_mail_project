# E5 historical email retrieval

Validation selected 20 neighbours. On the 1,500 test emails, 1,031 first suggestions were correct (68.73%). At 90% confidence, 124 emails were assigned and all 124 were correct. [Test metrics](test_metrics.csv) · [Confidence thresholds](confidence_thresholds.csv)

[Per-project scores](per_project_metrics.csv) · [Individual predictions](test_predictions.csv) · [Historical neighbours for each test email](retrieved_emails.csv)

## Validation by number of neighbours

![Validation by number of neighbours](validation_neighbors.png)

## Confusion matrix

Rows show the actual project and columns show the first suggestion. [Download counts](confusion_matrix.csv)

![Confusion matrix](confusion_matrix.png)
