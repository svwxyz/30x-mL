# Student Study Hours & Exam Score Clustering (K-Means)

## Overview
This project groups students into clusters based on their study hours and exam scores using K-Means clustering.

## Dataset
- File: `data.csv`
- Records: 30
- Features:
  - `Study Hours`
  - `Exam Score`

## Approach
1. Load the dataset using pandas.
2. Select `Study Hours` and `Exam Score` and convert them to `float64`.
3. Standardize the features using `StandardScaler`.
4. Use the elbow method (inertia for `k` from 1 to 10) to estimate a good number of clusters.
5. Train a `KMeans` model with `n_clusters=3` (`random_state=42`).
6. Assign cluster labels to the dataset.
7. Visualize the clusters with a seaborn scatterplot.

## Files
- `main.ipynb` — Notebook containing the full clustering workflow.
- `data.csv` — Dataset used by the notebook.

## Requirements
- Python 3
- pandas
- matplotlib
- seaborn
- scikit-learn

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```
2. Open and run the notebook:
   ```bash
   jupyter notebook main.ipynb
   ```

## Author
Sumit Vishwakarma

## Date
2026-12-29
