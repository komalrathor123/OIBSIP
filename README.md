# Wine Quality Prediction (OIBSIP - Data Analytics Level 2, Task 2)

## Project Overview
This project predicts red wine quality based on physicochemical properties using three supervised classification algorithms: **Random Forest Classifier**, **SGD Classifier**, and **Support Vector Classifier (SVC)**.

## Dataset
* **File:** `winequality-red.csv` (UCI Machine Learning Repository)
* **Features:** `fixed acidity`, `volatile acidity`, `citric acid`, `residual sugar`, `chlorides`, `free sulfur dioxide`, `total sulfur dioxide`, `density`, `pH`, `sulphates`, `alcohol`
* **Target:** `quality` converted into binary labels (`1` = Good Quality for score $\ge 7$, `0` = Not Good for score $< 7$)

## Workflow & Methodology
1. **Exploratory Data Analysis:** Checked missing values, quality score distribution, and feature correlations using a heatmap.
2. **Preprocessing:** Split data (80/20 stratified) and standardized features using `StandardScaler`.
3. **Model Training & Evaluation:** Trained and compared Random Forest, SGD, and SVC classifiers using accuracy, precision, recall, F1-score, and a confusion matrix.
4. **Feature Importance:** Identified key chemical drivers using Random Forest feature importances.

## Key Findings
* **Best Model:** **Random Forest Classifier** achieved the highest accuracy (~94%), outperforming SVC and SGD.
* **Top Predictors:** Higher **alcohol**, **sulphates**, and **citric acid** positively influence wine quality, whereas higher **volatile acidity** negatively affects it.