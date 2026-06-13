# Model Card

## Model Name
Random Forest Churn Prediction Model

## Problem
Predict customer churn within the next 60 days.

## Dataset
rfm_modeling_snapshot.csv

## Target Variable
churn_next_60d

## Selected Model
Random Forest Classifier

## Performance

| Metric | Value |
|----------|---------|
| Accuracy | 0.802 |
| Precision | 0.801 |
| Recall | 0.769 |
| F1 Score | 0.785 |
| ROC-AUC | 0.853 |

## Important Features

1. recency_days
2. last_visit_days_ago
3. monetary_180d
4. avg_discount_pct_180d
5. days_since_signup

## Intended Use

Identify customers at risk of churn so retention teams can intervene proactively.

## Limitations

Performance may decline if customer behavior changes significantly over time.