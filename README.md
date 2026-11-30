# Toxic Comment Detection — NLP Final Project

End-to-end Natural Language Processing (NLP) project for detecting and classifying toxic online comments, developed as part of the **NLP Final Project** course (instructor: Marion Schaeffer, oral defense in January 2027)[span_1](start_span)[span_1](end_span).

## Problem Statement
Online platforms face high volumes of abusive or harmful comments across multiple dimensions (such as toxicity, severe toxicity, obscenity, threats, insults, and identity hate). The objective of this project is to build a reproducible NLP classification pipeline, perform an in-depth exploratory data analysis (EDA), compare classical and Transformer-based architectures on the exact same test split, and evaluate performance with task-adapted metrics and error analysis[span_2](start_span)[span_2](end_span).

## Dataset
* **Intended Dataset:** Jigsaw Toxic Comment Classification Dataset (via Kaggle / Hugging Face)
* **Data Policy:** Large raw datasets and trained model weights are **not** committed to this repository; download instructions or scripts are placed under `data/`[span_3](start_span)[span_3](end_span).

## Planned Approaches & Comparison
All models will be trained and evaluated on the **same data split and test set**[span_4](start_span)[span_4](end_span), comparing performance as well as inference time, model size, data/compute requirements, and interpretability[span_5](start_span)[span_5](end_span):
1. **Baseline:** TF-IDF vectorization + Logistic Regression (fast, interpretable baseline)[span_6](start_span)[span_6](end_span).
2. **Neural / Transformer Model:** Fine-tuned Transformer model (e.g., `DistilBERT` / `CamemBERT` or sentence-embedding classifier)[span_7](start_span)[span_7](end_span).

## Evaluation Plan
* **Metrics:** Precision, recall, and F1-score (macro and per-class), confusion matrix, and ROC-AUC where relevant[span_8](start_span)[span_8](end_span).
* **Deliverables in Evaluation:** Unified test-set results table, concrete error analysis (e.g., sarcasm, context ambiguity, false positives), discussion of limitations and biases, fixed random seeds, and reproducible commands[span_9](start_span)[span_9](end_span).

## Repository Structure
```text
project/
├── README.md
├── requirements.txt
├── .env.example
├── data/            # download script, small samples only
├── notebooks/       # EDA and experiments (with executed outputs)
├── src/             # preprocessing, models, training, evaluation
├── app/             # interactive demo (Streamlit / Gradio / CLI)
└── reports/         # figures, results tables, presentation slides (PDF)
