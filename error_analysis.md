Error Analysis Report
Overview
The Random Forest model achieved:

Accuracy: 80.2%
Precision: 80.1%
Recall: 76.9%
ROC-AUC: 85.3%
To better understand model limitations, false positives and false negatives were reviewed.


False Positive Analysis
False positives are customers predicted as churners who actually remained active.

Customer Example 1
Customer Index: 1968

Recency Days: 80
Frequency: 2
Monetary Value: 1641
Reason:

The customer had moderate inactivity and engagement patterns similar to churners, causing the model to classify them as high risk.

Business Impact:

A retention offer may be sent unnecessarily.


Customer Example 2
Customer Index: 436

Recency Days: 151
Frequency: 1
Monetary Value: 729
Reason:

High recency strongly resembles churn behavior even though the customer ultimately remained active.

Business Impact:

Retention cost increases slightly but customer relationship remains unaffected.


Customer Example 3
Customer Index: 733

Recency Days: 89
Frequency: 2
Monetary Value: 2020
Reason:

Moderate engagement combined with inactivity created a churn-like profile.


Customer Example 4
Customer Index: 1203

Recency Days: 81
Frequency: 1
Monetary Value: 494
Reason:

Low purchase frequency and low spending caused elevated churn prediction.


Customer Example 5
Customer Index: 1016

Recency Days: 133
Frequency: 2
Monetary Value: 1167
Reason:

Long inactivity period was interpreted as churn risk.


False Negative Analysis
False negatives are customers predicted as retained who actually churned.

These are more expensive business errors.

Customer Example 1
Customer Index: 1800

Recency Days: 24
Frequency: 1
Monetary Value: 372
Reason:

Recent activity made the customer appear healthy even though they later churned.

Business Impact:

Missed retention opportunity.


Customer Example 2
Customer Index: 2237

Recency Days: 57
Frequency: 6
Monetary Value: 3353
Reason:

Strong purchase history caused the model to underestimate churn risk.

Business Impact:

Loss of a high-value customer.


Customer Example 3
Customer Index: 590

Recency Days: 69
Frequency: 1
Monetary Value: 865
Reason:

Behavior did not clearly resemble churners despite actual churn.


Customer Example 4
Customer Index: 1132

Recency Days: 36
Frequency: 2
Monetary Value: 779
Reason:

Recent engagement reduced predicted risk.


Customer Example 5
Customer Index: 866

Recency Days: 15
Frequency: 1
Monetary Value: 425
Reason:

Customer appeared active shortly before churn occurred.


Business Interpretation
False negatives are more costly than false positives because they represent customers who churn without receiving retention treatment.

Future model improvements should focus on increasing recall while maintaining acceptable precision.

Potential improvements include:

More behavioral features
Campaign-response history
Time-series engagement features
Customer complaint severity indicators