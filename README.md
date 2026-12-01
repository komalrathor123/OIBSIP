# Sentiment Analysis on Twitter Data

## Overview
This project performs Natural Language Processing (NLP) and machine learning classification to categorize tweets into **Positive**, **Neutral**, and **Negative** sentiments as part of the Oasis Infobyte Data Analytics Internship (Level 1 — Task 4).

## Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NLTK, Scikit-learn, Matplotlib, Seaborn, WordCloud
- **Environment:** Jupyter Notebook (VS Code)

## Workflow & Key Steps
1. **Data Cleaning & Exploration:** Handled missing entries, mapped numeric sentiment labels (`-1`, `0`, `1`) to readable classes, and visualized sentiment class distribution.
2. **Text Preprocessing:** Lowercased text, removed punctuation/numbers, and filtered English stopwords using NLTK.
3. **Feature Extraction:** Transformed processed text into numerical features using `TfidfVectorizer`.
4. **Model Training & Evaluation:** Trained and compared **Multinomial Naive Bayes** and **Logistic Regression** models using accuracy, precision, recall, F1-score, and a confusion matrix.
5. **Visualization & Error Analysis:** Generated sentiment-specific WordClouds and analyzed misclassified tweets to understand edge cases like sarcasm and ambiguous phrasing.

## Key Findings
- **Logistic Regression** outperformed Multinomial Naive Bayes in overall classification accuracy and F1-score across all three sentiment categories.
- Misclassifications primarily occurred on short or sarcastic tweets where context beyond individual word frequencies is required.