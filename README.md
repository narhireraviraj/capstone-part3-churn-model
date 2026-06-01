# Part 3: Churn Prediction Model

This repository contains the machine learning pipeline for predicting 60-day customer churn. The model uses pre-snapshot features (strictly before 2025-09-30) to ensure no data leakage occurs. 
## steps to run the model:

python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook churn_model.ipynb
## Files Included

- `churn_model.ipynb`: End-to-end notebook covering feature engineering, train/val/test splitting, baseline vs XGBoost modeling, and threshold tuning.
- `model.pkl`: The serialized XGBoost classifier.
- `model_columns.json`: List of exact feature columns the model expects. This is required to align incoming data correctly.
- `metrics.json`: Validation metrics including ROC-AUC, Precision, Recall, and the selected business threshold.
- `error_analysis.md`: Breakdown of false positives and false negatives with specific customer IDs.
- `model_card.md`: Documentation on intended use, limitations, and ethical considerations.

## Loading the Model

If you want to use the saved model in your own script, make sure to align the columns using the JSON file:

```python
import joblib
import pandas as pd
import json

model = joblib.load('model.pkl')
with open('model_columns.json', 'r') as f:
    expected_cols = json.load(f)

# Assuming 'df' customer features
df = df.reindex(columns=expected_cols, fill_value=0)
probabilities = model.predict_proba(df)[:, 1]