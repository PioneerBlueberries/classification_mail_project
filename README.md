# Email-to-project classification

Six methods assign emails to one of 30 projects. All six were evaluated on the same 1,500 synthetic English test emails. [Shared dataset](data/)

## Test results

| Model | Top-1 accuracy ↑ | Log loss ↓ | Accuracy on assignments with confidence > 90% |
| --- | ---: | ---: | ---: |
| CatBoost + E5 | 96.07% | 0.1526 | 100.00% |
| CatBoost | 94.20% | 0.1845 | 99.56% |
| TF-IDF + logistic regression | 92.07% | 0.5028 | 100.00% |
| Multilingual E5 + project signals | 89.13% | 0.4157 | 100.00% |
| BGE reranker | 80.33% | 0.7229 | 96.64% |
| E5 historical email retrieval | 68.73% | 1.2816 | 100.00% |

## Methods

| Model | How it identifies a project | Results |
| --- | --- | --- |
| **TF-IDF + logistic regression** | Learns which words, phrases and email participants are associated with each project. | [Metrics and charts](outputs/TFIDF/) |
| **Multilingual E5 + project signals** | Matches each email to project descriptions by meaning, then uses participants and project references to refine the ranking. | [Metrics and charts](outputs/multilingual-e5-base/) |
| **CatBoost + E5** | Combines CatBoost project scores with votes from similar historical emails. Validation selected a 45% weight for E5. | [Metrics and charts](outputs/CatBoost-E5/) |
| **CatBoost** | Scores each email–project pair using the project description, contacts, domain, site and references. | [Metrics and charts](outputs/CatBoost/) |
| **E5 historical email retrieval** | Finds similar labelled emails and lets their projects vote on the assignment. | [Metrics and charts](outputs/E5-neighbors/) |
| **BGE reranker** | Reads each email alongside five shortlisted project cards and reorders the suggestions. | [Metrics and charts](outputs/BGE-reranker/) |

[Compare all six methods in Excel](outputs/2026-12-01-model-comparison/Email%20Project%20Classification%20-%20Model%20Comparison.xlsx)
