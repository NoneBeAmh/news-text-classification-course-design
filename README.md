# News Text Classification Course Design

A complete, reproducible machine-learning project for classifying HuffPost news into six categories:
`BUSINESS`, `ENTERTAINMENT`, `POLITICS`, `SCIENCE`, `SPORTS`, and `TECH`.

## Results

- Dataset snapshot: 11,942 articles
- Features: document-level binary One-Hot / Multi-Hot and TF-IDF
- Models: BernoulliNB, LogisticRegression, LinearSVC
- Best pipeline: TF-IDF + LinearSVC
- Test Accuracy: 0.8066
- Test Macro-F1: 0.8067

## Run

```bash
python -m pip install -r requirements.txt
jupyter notebook news_text_classification.ipynb
```

The included `news_data.csv` makes the notebook reproducible offline. Set `REFRESH_DATA=True`
inside the notebook to download and resample the public source dataset.

## Files

- `news_text_classification.ipynb`: complete source and outputs
- `news_text_classification.html`: static rendered report
- `news_data.csv`: sampled dataset snapshot
- `news_classifier.joblib`: fitted best pipeline
- `model_metadata.json`: experiment metadata
- `requirements.txt`: dependencies

## Data source

Rishabh Misra, *News Category Dataset*, arXiv:2209.11429 (2022). The dataset was collected
from HuffPost and is published under CC BY 4.0 on Kaggle.

## Repository

https://github.com/NoneBeAmh/news-text-classification-course-design
