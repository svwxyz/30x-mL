# Student Placement Prediction

A simple machine learning project that predicts whether a student gets **placed** based on CGPA, IQ, communication skills, technical skills, internship, and projects using Logistic Regression.

## What's in the project

```
mL03-studentPlacement-prediction/
├── data/data.csv    # 99 students, 7 columns
├── main.ipynb       # Notebook with the full workflow
└── README.md
```

**Dataset columns:** `CGPA`, `IQ`, `Communication_Skills`, `Technical_Skills`, `Internship`, `Projects`, `Placement` (the target).

## What the notebook does

1. Loads the CSV with pandas.
2. One-hot encodes the categorical feature columns with `pd.get_dummies`.
3. Maps `Placement` to numeric labels (`Placed` = 1, `Not Placed` = 0).
4. Selects the encoded features and `Placement` as the target.
5. Splits the data 80/20 into train and test sets.
6. Trains a `LogisticRegression` model.
7. Predicts test labels and compares them with actual labels.
8. Evaluates using a classification report (precision, recall, f1-score).

## Result

| Class | Precision | Recall | F1-score | Support |
| --- | --- | --- | --- | --- |
| 0 (Not Placed) | 1.00 | 1.00 | 1.00 | 8 |
| 1 (Placed) | 1.00 | 1.00 | 1.00 | 12 |

**Accuracy:** 1.00 (20 test samples)

## How to run

```bash
pip install pandas scikit-learn jupyter
jupyter notebook main.ipynb
```

## Author

**Sumit Vishwakarma** — December 26, 2026
