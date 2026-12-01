# TF-IDF + participants

I evaluated the logistic regression on 1,500 held-out synthetic emails using the weights from iteration 14. It ranked the correct project first for **1,381 emails (92.07%)** and in the top three for **1,442 (96.13%)**. Test log loss was **0.5028**. [Full test metrics](test_metrics.csv) · [Metrics for each project](per_project_metrics.csv)

At a confidence threshold of 90%, the model assigned 593 emails and deferred 907. All 593 assignments were correct on this test. [Threshold results](confidence_thresholds.csv)

## Training and validation

![Training and validation log loss, accuracy and macro precision by L-BFGS iteration](learning_curves.png)

## Which projects were confused?

Rows are actual projects and columns are first suggestions. For example, six Fare Bridge emails were assigned to Market Basket. The CSV includes all 30 project names and IDs. [Download matrix counts](confusion_matrix.csv)

![Confusion matrix for the 1,500 TF-IDF test predictions](confusion_matrix.png)

[Open the original notebook](../../TFIDF/Email%20Project%20Classification.ipynb)
