Customer Delinquency Prediction
📌 Project Overview

This project uses Machine Learning to predict a customer's next payment status based on their financial information and previous payment history.

The model classifies customers into three categories:

0 — On-time
1 — Late
2 — Missed

The project uses a Random Forest Classifier to learn patterns from customer financial data and payment history.

Note: The available dataset contains payment history from Month 1 to Month 6. Therefore, the current implementation uses previous-month information to predict a subsequent payment status. A true Month 7 prediction can be made once Month 7 data is available for evaluation.



🎯 Objectives
Analyze customer financial and demographic information.
Use historical payment behavior to identify delinquency patterns.
Predict payment status using Random Forest.
Evaluate the model using:
Accuracy
R² Score
Allow users to enter customer information and obtain a predicted payment status.



🌲 Machine Learning Model
The project uses a Random Forest Classifier.
