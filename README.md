# 🏦 Loan Payback Prediction - Kaggle Playground S5E11

## 📋 Project Overview
This repository contains a streamlined, production-ready solution for the Kaggle Playground Series S5E11 competition. The goal is to predict whether a loan applicant will pay back their loan (binary classification).

**Key Focus:** - **Clean Code Architecture:** Modular design using a central `Config` class.
- **Reproducibility:** Environment-agnostic path handling (works seamlessly on Kaggle, Local Windows/Linux/Mac).
- **Ensemble Modeling:** Stacked approach using LightGBM, XGBoost, and CatBoost.

## 🛠️ Project Structure
```text
├── data/                  # Data files (train.csv, test.csv) - Not included in repo
├── notebooks/             # Jupyter Notebooks
│   └── loan_prediction.ipynb
├── README.md              # Project documentation
└── requirements.txt       # Python dependencies