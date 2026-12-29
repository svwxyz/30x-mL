# Customer Segmentation (K-Means)

## Overview
This project segments customers into groups based on `Age` and `Spending Score` using K-Means clustering.

## Dataset
- File: `data.csv`
- Records: 30
- Features:
  - `Age`
  - `Spending Score`

## Approach
1. Load the dataset with pandas.
2. Standardize the features using `StandardScaler`.
3. Compute inertia for cluster counts `k` from 1 to 10 to apply the elbow method.
4. Plot the inertia curve to visualize the trade-off.
5. Train a `KMeans` model with `n_clusters=3` (`random_state=42`).
6. Add the predicted cluster labels to the DataFrame.
7. Visualize customer clusters using a seaborn scatterplot of `Age` vs `Spending Score`.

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
