# Customer Segmentation Analysis (OIBSIP - Data Analytics Level 1, Task 2)

## Project Overview
This project segments mall customers into distinct behavioural groups using **K-Means Clustering** based on their annual income and spending score, helping businesses design targeted marketing strategies.

## Dataset
* **File:** `Mall_Customers.csv`
* **Features Used:** `Annual Income (k$)`, `Spending Score (1-100)`

## Workflow & Methodology
1. **Data Inspection & Cleaning:** Checked data types, descriptive statistics, missing values, and duplicates.
2. **Feature Scaling:** Standardized selected features using `StandardScaler`.
3. **Optimal Clusters ($K$):** Used the **Elbow Method** (WCSS) to identify $K = 5$ as the optimal number of clusters.
4. **Clustering & Visualization:** Trained `KMeans(n_clusters=5)` and visualized segments using scatter plots and count bar charts.
5. **Customer Profiling:** Analyzed mean income, spending score, and age per cluster to recommend targeted marketing actions.

## Key Customer Segments Identified
* **Standard / Balanced Customers:** Medium income, medium spending score.
* **VIP / Target Customers:** High income, high spending score.
* **Careful / Savers:** High income, low spending score.
* **Impulsive Spenders:** Low income, high spending score.
* **Budget-Conscious Customers:** Low income, low spending score.