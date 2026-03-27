# Diamond Price Prediction Notebook

This project contains an end-to-end exploratory data analysis and baseline machine learning workflow using Seaborn's built-in diamonds dataset.

## Project Overview

The notebook covers:

- Loading the dataset from Seaborn
- Basic EDA (`head`, `info`, null checks, duplicate checks, correlations)
- Data cleaning (filtering invalid dimensions)
- Feature engineering (`volume = x * y * z`)
- Categorical encoding for `cut`, `color`, and `clarity`
- Train/test split
- Feature scaling with `StandardScaler`
- Training a `LinearRegression` model
- Model evaluation using MSE, MAE, RMSE, and $R^2$

## Files

- `diamond.ipynb`: Main notebook with all analysis and modeling steps.

## Requirements

Install these Python packages before running the notebook:

- numpy
- pandas
- matplotlib
- seaborn
- scikit-learn
- jupyter

## Setup

From the project folder, install dependencies:

```powershell
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

Then launch Jupyter Notebook:

```powershell
jupyter notebook
```

Open `diamond.ipynb` and run cells from top to bottom.

## Notebook Workflow Summary

1. Import libraries and load the diamonds dataset.
2. Inspect structure and basic statistics.
3. Remove rows with non-positive dimensions (`x`, `y`, `z`).
4. Create a new `volume` feature and drop `x`, `y`, `z`.
5. Encode categorical columns to numeric values.
6. Split into training and testing sets.
7. Scale features using `StandardScaler`.
8. Train a linear regression model.
9. Evaluate model performance.

## Notes

- The notebook includes intermediate outputs and visualizations from earlier runs.
- For reproducible results, keep `random_state=42` in train/test split.
- If you change feature scaling logic, ensure the model predicts on consistently scaled data.

## Future Improvements

- Add proper duplicate removal (`df = df.drop_duplicates()`).
- Compare multiple models (Ridge, Lasso, Random Forest, XGBoost).
- Use cross-validation and hyperparameter tuning.
- Save the trained model and scaler for reuse.
