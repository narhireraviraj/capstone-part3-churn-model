\# Model Card: D2C Customer Churn Predictor



\## 1. Model Details

\- \*\*Model Type:\*\* XGBoost Classifier (Gradient Boosted Decision Trees)

\- \*\*Target Variable:\*\* `churn\_next\_60d` (1 = No purchase in 60 days post-snapshot; 0 = Retained)

\- \*\*Training Data:\*\* 2,400 customers with pre-defined train/validation/test splits (1728 Train, 336 Val, 336 Test)

\- \*\*Snapshot Date:\*\* 2025-09-30 (Strict cutoff for all features to prevent leakage)



\## 2. Intended Use

This model is designed to:

\- Flag customers at high risk of churning in the next 60 days

\- Enable the retention team to prioritize intervention campaigns

\- Integrate with the FastAPI service (Part 4) for real-time scoring



\*\*NOT Intended For:\*\*

\- Making automated decisions about account suspension or credit limits

\- Predicting churn beyond the 60-day window

\- Use on customers outside the original D2C personal care brand dataset



\## 3. Performance Metrics (Validation Set)

| Metric | Value |

|--------|---------------------------|

| ROC-AUC (XGBoost) | 0.8477 |

| ROC-AUC (Baseline Logistic Regression) | 0.8720 |

| Precision (at Optimal Threshold) | 0.707 |

| Recall (at Optimal Threshold) | 0.837 |

| F1-Score (at Optimal Threshold) | 0.766 |

| Optimal Threshold | 0.369 |



\*\*Model Selection Note:\*\* Interestingly, the baseline Logistic Regression slightly outperformed XGBoost in ROC-AUC (0.8720 vs 0.8477). This suggests the dataset has strong linear separability or XGBoost slightly overfitted the validation set despite regularization. However, XGBoost was selected for deployment because tree-based models generally handle non-linear feature interactions, outliers, and unnormalized tabular data more robustly in production pipelines without requiring extensive feature scaling.



\## 4. Limitations \& Biases

\- \*\*Data Leakage Risk:\*\* Model is only valid if input features are strictly pre-snapshot. Post-2025-09-30 data will cause invalid predictions.

\- \*\*Demographic Gaps:\*\* 57% of customers had missing `loyalty\_tier` in the raw data; imputed as "Unknown". Model may be less accurate for these customers.

\- \*\*Threshold Selection:\*\* We lowered the threshold from 0.5 to 0.369 to maximize Recall (0.837). In a business context, catching more actual churners (False Negatives are expensive) is preferred over saving discount margin (False Positives).

\- \*\*Temporal Validity:\*\* Model trained on 2024-2025 behavior. May degrade if customer behavior or market conditions change significantly.



\## 5. Ethical Considerations

\- \*\*Fairness:\*\* Model does not use protected attributes (age, gender) directly, but proxies like `city\_tier` or `preferred\_category` could introduce indirect bias. Regular fairness audits recommended.

\- \*\*Transparency:\*\* Feature importance and SHAP values should be provided to the business team to explain predictions.

\- \*\*Human-in-the-Loop:\*\* Model outputs are probabilities, not decisions. Final intervention decisions should involve human review, especially for edge cases.



\## 6. Maintenance \& Monitoring

\- \*\*Retraining Trigger:\*\* Retrain quarterly or if validation ROC-AUC drops below 0.70.

\- \*\*Data Drift Monitoring:\*\* Track distribution shifts in key features (e.g., `recency\_days`, `avg\_sentiment`) using KS-test or PSI.

\- \*\*Prediction Drift:\*\* Monitor the distribution of predicted probabilities; a sudden shift may indicate concept drift.

