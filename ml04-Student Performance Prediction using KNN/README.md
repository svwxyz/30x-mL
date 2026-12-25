# Student Performance Prediction using KNN

## Overview
This project predicts a student's performance category (**Good**, **Average**, or **Poor**) using a K-Nearest Neighbors (KNN) classifier.

## Dataset
- File: `data/data.csv`
- Records: 30
- Features:
  - `Study_Hours`
  - `Attendance`
  - `Previous_Marks`
- Target:
  - `Performance` (Good / Average / Poor)

## Approach
1. Load the dataset with pandas.
2. Split features (`x`) and target (`y`).
3. Perform an 80/20 train-test split (`random_state=42`).
4. Scale features using `StandardScaler`.
5. Train a `KNeighborsClassifier` with `n_neighbors=3`.
6. Predict on the test set and evaluate results.

## Files
- `main.ipynb` — Jupyter notebook with the full workflow.
- `main.txt` — Text export of the notebook code/content with the same formatting.
- `data/data.csv` — Dataset used for training and testing.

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
