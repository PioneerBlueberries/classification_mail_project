# Email-to-project classification

Five methods assign emails to one of 30 projects. All five were evaluated on the same 1,500 synthetic English test emails. [Shared dataset](data/)

| Model | How it identifies a project | Results |
| --- | --- | --- |
| **TF-IDF + logistic regression** | Learns which words, phrases and email participants are associated with each project. | [Metrics and charts](outputs/TFIDF/) |
| **Multilingual E5 + project signals** | Matches each email to project descriptions by meaning, then uses participants and project references to refine the ranking. | [Metrics and charts](outputs/multilingual-e5-base/) |
| **CatBoost** | Scores each email–project pair using the project description, contacts, domain, site and references. | [Metrics and charts](outputs/CatBoost/) |
| **E5 historical email retrieval** | Finds similar labelled emails and lets their projects vote on the assignment. | [Metrics and charts](outputs/E5-neighbors/) |
| **BGE reranker** | Reads each email alongside five shortlisted project cards and reorders the suggestions. | [Metrics and charts](outputs/BGE-reranker/) |

[Compare all five methods in Excel](outputs/2026-12-01-model-comparison/Email%20Project%20Classification%20-%20Model%20Comparison.xlsx)
