# Bank Customer Churn Prediction

**Aspiring Data Analyst portfolio project | Python, pandas, scikit-learn**

Machine Learning project that predicts whether a bank customer is likely to leave the bank (churn), using Random Forest — **86.5% accuracy**.

- **Author:** Chinchumari Vanaja — B.Tech (Computer Science), aspiring Data Analyst, based in Hyderabad, Telangana
- **LinkedIn:** https://www.linkedin.com/in/chinchumari-vanaja-1a774834a
- **GitHub:** https://github.com/vanajachinchumari-ship-it

## Project Overview

This project predicts whether a bank customer is likely to leave the bank (churn) using Machine Learning.

## Dataset

Bank customer records with demographics (age, gender, country), account details (balance, number of products held, tenure, credit score, estimated salary, active membership, credit card) and a churn label — in `Bank Customer Churn Prediction.s.csv`.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest

## Best Model

Random Forest with **86.5% accuracy**

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis (EDA)
4. Feature Engineering
5. Model Training
6. Model Evaluation
7. Feature Importance Analysis

## Key Findings

From the Random Forest feature-importance ranking (`feature_importance (1).csv`), the strongest signals for churn are:

- **Age** — 0.2216
- **Number of products held** — 0.1308
- **Balance** — 0.1201

Estimated salary (0.1186) and credit score (0.1169) follow closely. The full ranking is in `feature_importance (1).csv`.

## Result

The Random Forest model achieved **86.5% accuracy** and was selected as the final model.

## Files in This Repo

- `project 1.ipynb` — the full analysis notebook (data cleaning, EDA, model training and evaluation)
- `Bank Customer Churn Prediction.s.csv` — the dataset
- `customer_churn_model.pkl` — the trained Random Forest model
- `feature_importance (1).csv` — feature importance ranking from the Random Forest

## How to Run

1. Open `project 1.ipynb` in Jupyter Notebook or VS Code.
2. Run the cells top to bottom — the notebook covers data cleaning, EDA, model training, evaluation and feature importance.

## Portfolio

This is one of two featured projects on my GitHub profile, alongside Telco Customer Churn Analysis: https://github.com/vanajachinchumari-ship-it

- **Author:** Chinchumari Vanaja — B.Tech (Computer Science), aspiring Data Analyst, based in Hyderabad, Telangana
- **LinkedIn:** https://www.linkedin.com/in/chinchumari-vanaja-1a774834a
