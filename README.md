# Email-to-project classification

Two models assign emails to one of 30 projects. Both were evaluated on the same 1,500 synthetic English test emails.

| Model | How it identifies a project | Results |
| --- | --- | --- |
| **TF-IDF + logistic regression** | Learns which words, phrases and email participants are associated with each project. | [Metrics and charts](outputs/TFIDF/) |
| **Multilingual E5 + project signals** | Matches each email to project descriptions by meaning, then uses participants and project references to refine the ranking. | [Metrics and charts](outputs/multilingual-e5-base/) |

[Compare both models in Excel](outputs/2026-12-01-model-comparison/Email%20Project%20Classification%20-%20Model%20Comparison.xlsx)
