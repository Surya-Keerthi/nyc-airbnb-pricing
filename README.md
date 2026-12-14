# What Drives NYC Airbnb Prices?

A pricing analysis of New York City Airbnb listings for the **Stern Business Analytics Club** Insight Team (Fall 2026). We cleaned a snapshot of 29,918 listings, then used regression and tree-based models to find which listing traits drive the nightly price and to predict prices for new listings.

Team project with Isabel and Cindy. The notebooks in this repo are the parts I built: the data cleaning, the multivariate regression, the random forest and the ROC/AUC model comparison.

## Data

[Inside Airbnb](https://insideairbnb.com/get-the-data/) NYC snapshot (September 2026): 29,918 listings with 90 variables covering location, room type, size, amenities, booking rules, reviews and host details. See [`data/README.md`](data/README.md) for the files and key columns.

**Modeling sample:** 18,739 listings, after removing:
- listings missing a price, location, room type or size
- prices that had been filled in with the average ($306.12), since price is the outcome we predict
- the top 1% of prices (extreme outliers)

## Notebooks

| # | Notebook | What it does |
|---|---|---|
| 1 | [`01_data_cleaning`](notebooks/01_data_cleaning.ipynb) | Fills missing review scores, reviews per month and estimated revenue |
| 2 | [`02_multivariate_regression`](notebooks/02_multivariate_regression.ipynb) | Log-linear OLS regression of price on location, room type, amenities and stay type |
| 3 | [`03_random_forest`](notebooks/03_random_forest.ipynb) | Random forest regressor, tuned with GridSearchCV, plus feature importances |
| 4 | [`04_roc_auc`](notebooks/04_roc_auc.ipynb) | Classifies listings as above or below the median price; compares models with ROC curves and AUC |

## Results

**Multivariate regression** (outcome: log of nightly price, R² = 0.25)

| Variable | Effect on price |
|---|---|
| Short stay (under 30 nights vs. 30+) | +140.7% |
| Hotel room (vs. entire home) | −17% |
| Private room (vs. entire home) | −3.6% |
| Distance to Midtown | −2.2% per mile |
| Each additional amenity | +0.7% |

All effects above are statistically significant (p < 0.001). Shared rooms were not significantly different from entire homes.

**Random forest** (7 features: short stay, guests accommodated, amenity count, beds, distance to Midtown, bathrooms, pets allowed; 70/30 train/test split)

| Model | Test RMSE (log price) |
|---|---|
| Single decision tree | 0.583 |
| Random forest, untuned | 0.572 |
| **Random forest, tuned** | **0.538** |

Tuning (300 trees, 4 features per split, max depth 10, at least 10 listings per leaf) cut test error by about 6%. Stay type and number of guests were the most important features.

**Classification: above vs. below the median price ($179.63)**

| Model | Test accuracy | AUC |
|---|---|---|
| Null model (most frequent class) | ~51% | — |
| Logistic regression | 76.3% | 0.842 |
| Decision tree (tuned) | 77.3% | 0.858 |
| **Random forest** | **78.3%** | **0.864** |

## Run it yourself

```bash
pip install -r requirements.txt
```

Put the data files in `data/` (see [`data/README.md`](data/README.md)), then open the notebooks in Jupyter or Google Colab and run them in order.

## Notes

- The GridSearchCV step uses 5-fold cross-validation on the full modeling sample, following the club's course notebooks. Because that sample includes the test listings, the tuned forest's test RMSE is slightly optimistic.
- Data from Inside Airbnb, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
