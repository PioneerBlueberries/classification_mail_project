# BGE shortlist reranking

The retriever shortlisted the correct project for 1,468 of 1,500 test emails. Reranking corrected 25 first choices and introduced 206 errors, taking top-1 accuracy from 92.40% to 80.33%. [Test metrics](test_metrics.csv) · [Confidence thresholds](confidence_thresholds.csv)

[Per-project scores](per_project_metrics.csv) · [Individual predictions](test_predictions.csv) · [Results before and after reranking](reranking_metrics.csv)

## Retrieval and reranking accuracy

![Retrieval and reranking accuracy](reranking_metrics.png)

## Confusion matrix

Rows show the actual project and columns show the first suggestion. [Download counts](confusion_matrix.csv)

![Confusion matrix](confusion_matrix.png)
