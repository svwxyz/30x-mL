# Student Final Score Prediction (Linear Regression)

## Overview
This project predicts a student's final exam score based on study habits and academic indicators using a Linear Regression model.

## Dataset
- File: `data.csv`
- Records: 20
- Features:
  - `study_hours`
  - `attendance`
  - `previous_score`
  - `sleep_hours`
  - `practice_tests`
- Target:
  - `final_score`

## Approach
1. Load and inspect the dataset with pandas.
2. Check summary statistics and remove duplicate rows.
3. Visualize data with seaborn/matplotlib (distribution and study-hours vs final score).
4. Split features (`x`) and target (`y`).
5. Train/test split (`test_size=0.33`, `random_state=42`).
6. Train a `LinearRegression` model.
7. Predict on the test set and compare actual vs predicted scores.
8. Evaluate using:
   - Median Absolute Error
   - Mean Squared Error (MSE)
   - Root Mean Squared Error (RMSE)
   - R² Score
9. Inspect model coefficients by feature.

## Files
- `main.ipynb` — Notebook with the full workflow and evaluation.
- `data.csv` — Dataset.

## Requirements
- Python 3
- pandas
- seaborn
- matplotlib
- scikit-learn

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas seaborn matplotlib scikit-learn
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```

## Author
Sumit Vishwakarma

## Date
2026-12-30
