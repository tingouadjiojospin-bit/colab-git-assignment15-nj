# Loan Default Prediction (Assignment 15)

**Student:** NGOUADJIO Jospin

This project predicts which borrowers are likely to default on their loan, using the Bank Loan Default dataset from Kaggle (`bank-loan.csv`, 850 customers).

## Files

| File | Description |
|------|-------------|
| `Assignment_15_Loan_Default_NGOUADJIO_Jospin.ipynb` | Colab notebook with all the code and results |
| `bank-loan.csv` | Dataset |
| `README.md` | This file |

## What the notebook does

1. **Data analysis and cleaning:** summary statistics, charts, missing values (150 customers without a label are kept aside), one-hot encoding of the education level.
2. **Feature engineering:** 5 new features (total debt, credit card debt ratio, debt per income, job stability and home stability compared to age) and scaling with `StandardScaler`.
3. **Model:** Random Forest with balanced class weights, evaluated with accuracy, confusion matrix, classification report and feature importance.
4. **Explainability and fairness:** SHAP plots and a comparison of the model by age group and education level.
5. **Ethics:** fairness, privacy, transparency and suggested improvements.

## Main results (test set)

- Accuracy: 0.76
- Recall for defaults: 0.70
- Main factors: job stability, debt to income ratio and credit card debt.
- Fairness: disparate impact ratio of 0.83 for age (close to the 0.8 limit), and more false positives for customers with higher education (0.28 vs 0.14).

## How to run

Open the notebook in Google Colab and click **Runtime > Run all**. The dataset is loaded from this repository, so nothing needs to be uploaded.
