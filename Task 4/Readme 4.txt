Task 4: Loan Default Risk with Business Cost Optimization
Objective

The goal of this task is to predict the likelihood of a loan default and optimize the decision threshold using cost-benefit analysis. Instead of only maximizing accuracy, the model balances the business impact of false positives and false negatives.

Dataset:

Home Credit Default Risk Dataset
File used: application_train.csv
Target column: TARGET
1: Loan defaulted
0: Loan repaid

Steps:

1. Data Preparation
Handled missing values by filling numerical features with median.
Encoded categorical variables using one-hot encoding.
Applied StandardScaler for normalization.
Split dataset into train (80%) and test (20%) sets.
2. Models Trained
Logistic Regression
Applied scaling and increased iterations (max_iter=2000) to ensure convergence.
Baseline interpretable model.
CatBoost Classifier
Gradient boosting model optimized for categorical data.
Used verbose=0 for faster training in Kaggle notebooks.
3. Cost Optimization
Defined business costs:
False Negative (FN): 5000 (missed default → big loss).
False Positive (FP): 1000 (loan wrongly rejected).
Tuned probability threshold (not fixed at 0.5) to minimize total cost.
Business Cost: Optimized threshold reduced financial risk.

Results:

Logistic Regression: ~0.73
CatBoost: ~0.78
Logistic Regression: Higher recall, slightly more false positives.
CatBoost: Balanced precision-recall with lower total cost.

Business Cost:

Logistic Regression: Higher cost compared to CatBoost.
CatBoost: Achieved lowest total business cost → better for deployment.

Skills Gained:

Binary classification modeling.
Business-driven cost optimization.
Model interpretability and comparison.
Risk modeling for financial applications.