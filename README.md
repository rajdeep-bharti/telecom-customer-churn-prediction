# Telecom Customer Churn Prediction

Academic research project on predicting which telecom customers are likely to leave, so retention efforts can focus on the customers most at risk.

## Problem
Losing existing customers is costly. This project studies churn patterns in telecom data and compares approaches for identifying customers likely to churn.

## Data
- UCI Iranian Churn dataset
- 3,150 customer records
- Grouped 5-fold cross-validation used for evaluation

## Approach
- Data cleaning and exploratory analysis
- Compared multiple classification models, including Logistic Regression, Gradient Boosting and a regularised MLP (neural network)
- Evaluated models on accuracy, F1 score, churn recall and balanced accuracy — recall matters most, because missing a customer who is about to leave is the costly error

## Key results
- Gradient Boosting: best overall — 96.16% accuracy, 87.51% F1 score
- Regularised MLP-3: best churn recall at 88.02% and best balanced accuracy at 92.39%
- Logistic Regression: churn recall of only 43.41%, showing a simple linear model misses most churners

## Tools
Python, Excel, data analysis and machine learning coursework concepts

## What I learned
How to compare models fairly, why accuracy alone is misleading on imbalanced data, and how to present results in a way a business team can act on.

---
*Academic research project by Rajdeep Bharti, M.Sc. Data Science, Chandigarh University.*
