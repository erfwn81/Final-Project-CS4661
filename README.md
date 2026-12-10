# CS 4661 Final Project - House Prices

Our final project for CS 4661 (Introduction to Data Science) at Cal State LA.
We used the Kaggle competition [House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques), which has data on 1,460 houses sold in Ames, Iowa with 79 features each.

## What we did
- **EDA** - price distribution, missing values, correlations, outliers
- **Regression** - predict SalePrice with Linear Regression, Ridge, Lasso, KNN, Decision Tree, Random Forest and Gradient Boosting (5-fold cross-validation)
- **Overfitting** - Ridge/Lasso alpha tuning and decision tree depth vs error
- **Classification** - predict if a house is in the top 25% of prices with Logistic Regression, KNN, Decision Tree, Random Forest and Gradient Boosting, compared with ROC curves and AUC
- **K-Means clustering** - group similar houses (elbow method + silhouette score)
- **Kaggle submission** - average of Lasso and Gradient Boosting

## Files
| File | Description |
|---|---|
| `HousePrices_Final.ipynb` | Final notebook with all the code and results |
| `GroupProject(HousePrices).ipynb` | Our first version (regression + ROC curves) |
| `figures/` | Plots saved by the notebook (used in the report and slides) |
| `submission.csv` | Our predictions for Kaggle |

## How to run
1. Download `train.csv` and `test.csv` from the [Kaggle data page](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques/data) and put them in the same folder as the notebook (the data is not in this repo because of Kaggle's rules).
2. Install the libraries:
   ```
   pip install -r requirements.txt
   ```
3. Open `HousePrices_Final.ipynb` in Jupyter and run all cells (takes about 1-2 minutes).

## Team
| Name | Responsibility |
|---|---|
| | |
| | |
| | |
| | |
