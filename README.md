# DA5401 A6: Imputation via Regression for Missing Data

**Name:** Ayush Kumar  
**Roll No:** DA24S019

---

## Overview

This assignment addresses missing data in the **UCI Credit Card Default Clients Dataset**. We implemented four strategies:

1. **Median Imputation (Dataset A)** – Fill missing values with column medians.
2. **Linear Regression Imputation (Dataset B)** – Predict missing values using linear regression.
3. **Non-Linear Regression Imputation (Dataset C)** – Predict missing values using non-linear regression (Decision Tree or KNN).
4. **Listwise Deletion (Dataset D)** – Remove rows containing missing values.

The performance of each strategy was assessed using **Logistic Regression** for classification.

---

## Files

- `UCI_Credit_Card.csv` – Dataset with artificially introduced missing values in `AGE`, `BILL_AMT1`, and `BILL_AMT2`.  
- `code.ipynb` – Jupyter Notebook with complete code, visualizations, and markdown explanations.  
- `README.md` – This file.  

---

## Instructions

1. Install dependencies:
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
