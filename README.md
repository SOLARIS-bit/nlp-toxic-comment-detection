# Toxic Comment Classification — NLP Final Project

End-to-end NLP project for toxic comment classification (aivancity — Instructor: Marion Schaeffer). The project is currently in the initial setup and scoping phase; experiments and implementation have not started yet.

## Team Members & Roles
- **Mahek MAKWANA** — Project setup, baseline modeling, evaluation & error analysis
- **Kennedy MBA** — Data pipeline, EDA & preprocessing, Transformer/neural modeling & demo

## Problem Statement & Planned Approach
We plan to build a text classification pipeline to detect and categorize toxic online comments on the same data split and test set:
- **Baseline model:** TF-IDF + Logistic Regression (or Linear model)
- **Neural / Transformer model:** Fine-tuned Transformer (e.g., `DistilBERT` or `CamemBERT` depending on dataset language)

## Planned Dataset
- **Source:** Jigsaw Toxic Comment Classification dataset (Kaggle / Hugging Face)
- **Data policy:** Large datasets and model weights are excluded via `.gitignore`; download instructions or scripts will be added in `data/`.

## Planned Evaluation Metrics
- Precision, recall, F1-score (macro and per class), and confusion matrix (plus ROC-AUC where relevant)
- Error analysis on failure cases (e.g., sarcasm, negations, false positives) and discussion of model limits and biases
- Fixed random seeds and documented commands for reproducibility

## Repository Structure
```text
nlp-toxic-comment-detection/
├── README.md
├── requirements.txt
├── .gitignore
├── .env.example
├── data/
├── notebooks/
├── src/
├── app/
└── reports/
```

## Setup & Usage (Planned)

```
git clone https://github.com/SOLARIS-bit/nlp-toxic-comment-detection.git
cd nlp-toxic-comment-detection
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```


(Training, evaluation, and demo commands will be added once the pipeline is implemented.)

## Key Dates

- Team & topic submission: End of November 2026
- Final repository submission: End of December 2026
- Oral defense & demo: January 2027
