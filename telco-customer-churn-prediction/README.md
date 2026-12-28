# Telco Customer Churn Prediction

## Overview
This project predicts customer churn (whether a customer will leave the service) using the Telco Customer Churn dataset. The notebook compares multiple classification models to evaluate performance.

## Dataset
- File: `data/data.csv`
- Records: 7,043
- Target: `Churn` (`Yes` / `No`)
- Features include customer demographics, subscribed services, contract/billing details, and charges (e.g., `tenure`, `Contract`, `MonthlyCharges`, `TotalCharges`, etc.).

## Approach
1. Load and clean data (`TotalCharges` converted to numeric; missing values handled).
2. Prepare features:
   - Drop `customerID` and `Churn` from features.
   - One-hot encode categorical variables.
   - Map `Churn` to binary labels (`No` -> 0, `Yes` -> 1).
3. Split data into train/test sets (70/30, `random_state=42`).
4. Scale features with `StandardScaler` (for Logistic Regression and KNN).
5. Train and evaluate models:
   - Logistic Regression
   - K-Nearest Neighbors (KNN)
   - Decision Tree
   - Random Forest
6. Compare models using Accuracy, Precision, Recall, and F1 Score.

## Files
- `main.ipynb` — Main notebook (with markdown explanations by workflow).
- `data/data.csv` — Dataset.

## Requirements
- Python 3
- pandas
- scikit-learn

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas scikit-learn
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```

## Author
Sumit Vishwakarma

## Date
2026-12-28
