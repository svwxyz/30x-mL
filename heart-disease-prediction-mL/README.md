# Heart Disease Prediction (ML)

## Overview
This project predicts whether a person has heart disease (`HeartDisease`: 0/1) using machine learning models on a clinical dataset. The notebook compares a Logistic Regression baseline with a K-Nearest Neighbors (KNN) classifier.

## Dataset
- File: `data/heart.csv`
- Records: 918
- Target: `HeartDisease`
- Features:
  - `Age`, `Sex`, `ChestPainType`, `RestingBP`, `Cholesterol`, `FastingBS`, `RestingECG`, `MaxHR`, `ExerciseAngina`, `Oldpeak`, `ST_Slope`

## Approach
1. Load and inspect the dataset with pandas.
2. Separate features (`x`) and target (`y`).
3. One-hot encode categorical features using `pd.get_dummies(...)`.
4. Split data into train/test sets (80/20, `random_state=42`).
5. Train and evaluate **Logistic Regression**.
6. Scale features with `StandardScaler` and train/evaluate **KNN** (`n_neighbors=4`).
7. Compare models using accuracy and classification report/confusion matrix.

## Results (from notebook run)
- **Logistic Regression**: Accuracy ~0.571
- **KNN (k=4, scaled features)**: Accuracy ~0.875

> Results may vary depending on environment and preprocessing choices.

## Files
- `main.ipynb` — Notebook containing the full workflow and evaluation.
- `data/heart.csv` — Dataset.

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
2026-12-26
