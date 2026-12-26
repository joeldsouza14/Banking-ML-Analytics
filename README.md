
# Bank Term Deposit Prediction

## Business Problem

Predict whether a customer is likely to subscribe to a bank term deposit and evaluate how machine learning can support targeted marketing campaigns and budget allocation.

## Dataset

- Source: UCI Bank Marketing Dataset
- Records: 45,211
- Original input features: 16
- Target: Term deposit subscription (Yes/No)
- Overall subscription rate: 11.7%

[Dataset Source and Attribution](https://doi.org/10.24432/C5K306)

## Methodology

- Exploratory Data Analysis (EDA)
- Data preprocessing and feature engineering
- Prevention of data leakage
- Time-based training, validation and testing
- Class imbalance handling
- Hyperparameter tuning
- Model explainability using SHAP
- Campaign budget simulation

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

## Final Model Performance

Selected model: Tuned XGBoost

| Test Metric | Result |
| ROC-AUC | 0.707 |
| Average Precision | 0.497 |
| Top 20% Precision | 55.1% |
| Top 20% Lift | 1.74x |

## Business Insights

- Model-based customer ranking can improve campaign targeting.
- Campaign budget simulation explores potential differences in net value under assumed costs and subscription values.
- SHAP analysis helps explain model predictions.

## Technologies Used

Python, Pandas, NumPy, Matplotlib, Scikit-learn, XGBoost, SHAP, Joblib and Jupyter Notebook.

## Limitations

The subscription rate changes considerably over time. Further validation, calibration and fairness assessment are required before real-world deployment.

## Project Notebook

[View Machine Learning Notebook](Bank_Term_Deposit_Prediction.ipynb)

## Author

Joel Dsouza

MSc Business Analytics, University of Limerick

[Connect on LinkedIn](https://www.linkedin.com/in/joel-dsouza-67481b31a)
