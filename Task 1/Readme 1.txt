Term Deposit Subscription Prediction (Bank Marketing Dataset)

Objective:
The goal of this project is to predict whether a bank customer will subscribe to a term deposit following a marketing campaign. This project applies supervised machine learning and explainable AI (XAI) techniques to understand customer behavior and provide actionable insights for targeted marketing.

Dataset:
Source: UCI Bank Marketing Dataset
Rows: ~45,000
Features: Demographic, economic, and campaign-related attributes (e.g., age, job, marital status, previous campaign outcomes).
Target Variable: y → whether the client subscribed (yes / no).

Approach:
1. Data Understanding & Preprocessing
Loaded dataset (bank.csv) with semicolon delimiter.
Performed exploratory data analysis (EDA) to examine feature distributions.
Encoded categorical variables using one-hot encoding and label encoding.
Standardized features for models requiring scaling (Logistic Regression).

2. Model Building:
Logistic Regression (baseline classification model).
Random Forest Classifier (ensemble, non-linear relationships).

3. Model Evaluation:
Confusion Matrix
Classification Report (Precision, Recall, F1-Score)
ROC Curve & AUC

4. Explainability (XAI):
Applied SHAP (SHapley Additive exPlanations) to interpret feature importance.
Explained 5 individual predictions to illustrate why a model made a decision.

Results:
Random Forest outperformed Logistic Regression with higher F1-Score and AUC.
Key Influencing Features (SHAP):
Previous campaign outcome (previous success/failure).
Contact type (cellular vs telephone).
Duration of last contact.
Employment variation rate.
Age & job type.



Business Insights:
Customers who were successfully contacted in previous campaigns are much more likely to subscribe again.
Cellular contacts are more effective than landline/telephone.
Longer call duration strongly correlates with higher subscription probability.
Marketing efforts should prioritize customers with positive past outcomes, reachable via mobile, and with relevant job/age demographics.

Tech Stack:
Python, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
SHAP for Explainable AI