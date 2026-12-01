# Email-to-project classification

I am testing how to identify which project an email belongs to. How often can I rank the right project first? How many emails can I assign automatically at an acceptable error rate? When confidence is too low, I can leave the email unassigned and show a shortlist for review.

## What I tested

I used 10,000 synthetic English emails and 30 fictional project cards. Every email has one known project. I use the oldest 7,000 emails for training, the next 1,500 for validation and the latest 1,500 to test both models. Each thread stays in one split. When scoring a reply, both models can read its subject and body plus up to two earlier messages in the reply chain.

### TF-IDF and logistic regression

I represent each email by its words and two-word phrases. TF-IDF gives more weight to distinctive terms and less weight to terms that occur throughout the training corpus. I add features for the sender, recipients, CCs and their domains. A multinomial logistic regression learns which combinations predict each of the 30 project IDs. For example, a work-order code can be informative even when the subject is just “Weekly update.” [TF-IDF notebook](TFIDF/Email%20Project%20Classification.ipynb)

### Multilingual E5 and project signals

I use a pretrained, frozen E5 encoder to turn the email and each project description into vectors. I rank the 30 cards by cosine similarity to see how far the wording alone gets me. For the hybrid model, I learn a shared weight for each of seven signals. These capture semantic similarity and matches on sender, recipient, CC, client domain, project name and project reference. A softmax turns the 30 candidate scores into project probabilities. E5 encodes text on the Apple GPU via MPS. L-BFGS fits the seven weights on the CPU. The current English corpus measures assignment quality in English. [E5 notebook](multilingual-e5-base/Mail%20to%20Project%20-%20Multilingual%20E5.ipynb)

## Results on the same 1,500 test emails

Both supervised models use the weights from the iteration with the highest validation accuracy.

| Method | Correct first choice | Correct within top 3 | Log loss ↓ |
|---|---:|---:|---:|
| TF-IDF + participants | **92.07%** | **96.13%** | 0.5028 |
| E5 similarity alone | 56.40% | 69.87% | — |
| E5 + project signals | 89.13% | 94.73% | **0.4157** |

TF-IDF gave 44 more correct first choices than the E5 hybrid. Adding project signals to E5 raised its top-1 accuracy by 32.73 percentage points over similarity alone. The dash marks a ranking evaluated without a probability-based loss. [Comparison workbook and confusion matrices](outputs/2026-12-01-model-comparison/Email%20Project%20Classification%20-%20Model%20Comparison.xlsx)

### Browse the outputs

| Model | Results | Graphs |
|---|---|---|
| TF-IDF + participants | [Metrics and project breakdown](outputs/TFIDF/) | [Learning curves](outputs/TFIDF/learning_curves.png) · [Confusion matrix](outputs/TFIDF/confusion_matrix.png) |
| Multilingual E5 + project signals | [Metrics and confidence thresholds](outputs/multilingual-e5-base/) | [Learning curves](outputs/multilingual-e5-base/learning_curves.png) · [Confusion matrix](outputs/multilingual-e5-base/confusion_matrix.png) |

**When can I leave an email unassigned?** I use the probability of the first-choice project as the confidence score. At a 90% threshold, TF-IDF accepted 593 emails and E5 with project signals accepted 920. Every accepted assignment was correct on this test. At 80%, E5 accepted 1,058 emails (70.53%) and deferred 442, including all 163 of its first-choice errors. These thresholds still need validation on real emails, especially messages about missing projects. [Threshold notebook with saved predictions](multilingual-e5-base/E5%20-%20Confidence%20threshold.ipynb)

## Experiments I want to try next

| Experiment | Question I want to answer |
|---|---|
| Combine TF-IDF and E5 scores | When the two models disagree, does combining their candidate scores recover more correct projects? |
| Use TF-IDF for emails deferred by E5 | On exactly the same deferred emails, which model puts the correct project in its top three more often? |
| Retrieve similar historical emails | Can previously confirmed emails identify a project when its card is sparse or the email uses an internal nickname? |

For each new method or combination, I will add its notebook, the signals it uses and its results here. I will tune combinations and thresholds on validation data. For the real-data pilot, I want to measure **coverage at the same observed precision** on an independently labelled sample of emails the existing rules leave unassigned.

## Run the notebooks

Run these commands from the repository root using Python 3.13.

```bash
python3.13 -m venv .venv
.venv/bin/python -m pip install -r multilingual-e5-base/requirements.txt
.venv/bin/jupyter lab
```

The E5 requirements include the shared notebook dependencies. The E5 experiment expects a Mac with MPS available and downloads the pinned model on first use if it is missing from the local cache. The TF-IDF and threshold notebooks run on CPU. The threshold notebook reads saved test predictions, so it can also run independently.
