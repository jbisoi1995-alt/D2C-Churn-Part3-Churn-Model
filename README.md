Customer Churn Prediction Model
Project Objective
The objective of this project is to predict whether a customer will churn within the next 60 days using historical customer behavior, transaction activity, support interactions, and engagement data.


Dataset
The project uses the D2C Churn Capstone dataset.

Main modeling table:

rfm_modeling_snapshot.csv
Target Variable:

churn_next_60d

Models Built
Baseline Model
Logistic Regression
Advanced Models
Random Forest
XGBoost

Model Performance
Model
Accuracy
Precision
Recall
F1 Score
ROC AUC
Logistic Regression
0.792
0.791
0.756
0.773
0.857
Random Forest
0.802
0.801
0.769
0.785
0.853
XGBoost
0.781
0.773
0.756
0.764
0.848
Selected Model:

Random Forest Classifier


Important Features
Top predictive features:

Recency Days
Last Visit Days Ago
Monetary Value
Average Discount Percentage
Days Since Signup

Files
03_Churn_Model.ipynb
model.pkl
metrics.json
model_card.md
error_analysis.md

How to Run
Install dependencies:

pip install -r requirements.txt

Open:

03_Churn_Model.ipynb

Run all cells sequentially.


Business Value
The model helps retention teams identify customers at risk of churn and prioritize intervention campaigns.