# Student Result Prediction (Decision Tree)

## Overview
This project predicts whether a student will **Pass** or **Fail** based on academic and activity-related features using Decision Tree classifiers.

## Dataset
- File: `data.csv`
- Records: 100
- Features:
  - `StudyHours`
  - `Attendance`
  - `PreviousMarks`
  - `Assignments`
  - `InternetAccess`
  - `Extracurricular`
- Target:
  - `Result` (Pass / Fail)

## Approach
1. Load the dataset with pandas.
2. Split features (`x`) and target (`y`).
3. Perform a train-test split (`test_size=0.3`).
4. Train two `DecisionTreeClassifier` models:
   - `criterion="gini"`
   - `criterion="entropy"`
5. Generate predictions on the test set.
6. Evaluate both models using `classification_report` and `accuracy_score`.

## Files
- `main.ipynb` — Notebook containing the full workflow.
- `data.csv` — Dataset used by the notebook.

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
2026-12-27
