# Credit Card Fraud Detection

## Overview
This project builds a machine learning classification pipeline to detect fraudulent credit card transactions on a heavily imbalanced dataset as part of the Oasis Infobyte Data Analytics Internship (Level 2 — Task 3).

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn
- **Environment:** Jupyter Notebook (VS Code)

## Workflow & Key Steps
1. **Exploratory Data Analysis (EDA):** Analyzed severe class imbalance (~0.17% fraud transactions), transaction amount distributions, and hourly transaction patterns.
2. **Preprocessing & Splitting:** Scaled `Time` and `Amount` features with `StandardScaler` and performed an 80/20 stratified train-test split to preserve fraud class ratios.
3. **Imbalance Handling & Model Training:** Trained **Logistic Regression** and **Decision Tree** classifiers using `class_weight='balanced'` to penalize missed fraud cases.
4. **Evaluation & Interpretation:** Evaluated models using Precision, Recall, F1-Score, and AUC-ROC curves instead of raw accuracy, and analyzed top predictive features.

## Key Insights
- **Recall** is prioritized over raw accuracy so fraudulent transactions are caught early without causing direct financial loss.
- Both models achieved strong AUC-ROC discrimination, with `V14`, `V4`, and `V12` emerging among the strongest fraud indicators.