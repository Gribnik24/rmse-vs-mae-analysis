# Apartment Popularity Problem – RMSE vs MAE

## Project Overview

This project explores the difference between two common regression metrics — **Root Mean Squared Error (RMSE)** and **Mean Absolute Error (MAE)** — by applying them to a real-world problem: predicting apartment rental prices.

The dataset comes from the Kaggle competition [Two Sigma Connect: Rental Listing Inquiries](https://www.kaggle.com/competitions/two-sigma-connect-rental-listing-inquiries/data). The goal is not to build the most accurate model, but to empirically observe how different error metrics behave in the presence of outliers and high variance.

The core idea is based on the mathematical difference between norms:

Generally speaking, the $l_k$ norm of a vector $v$ containing $n$ elements is given by  
$$|v|_k = (|v_1|^k + |v_2|^k + ... + |v_n|^k)^{1/k}.$$
$l_0$ defines the number of non-zero elements in the vector.  
$l_\infty$ (norm with $k = \infty$) gives the maximum absolute value in the vector.  
The larger the norm index $k$, the more focus is placed on larger values, while smaller ones are increasingly ignored.

- **MAE** corresponds to the $l_1$ norm — it treats all errors linearly.
- **RMSE** corresponds to the $l_2$ norm — it squares errors, amplifying the impact of large deviations.

As a result, **RMSE is more sensitive to outliers** than MAE. This project demonstrates that property using real data.

## Dataset

The dataset contains rental listings with features such as:

- `bathrooms`, `bedrooms`
- `price` (target variable)
- `interest_level` (low / medium / high)
- `latitude`, `longitude`
- `description`, `features`, `photos`, etc.

Only a subset of features was used for modeling to focus on the metric comparison rather than feature engineering.

## Project Structure

```
apartment-popularity/
│
├── apartment_popularity_problem.ipynb   # Main Jupyter Notebook
├── README.md                            # This file
└── (data)                               # train.json (not included in repo)
```

## Methodology

1. **EDA & Preprocessing**
   - Removed extreme outliers (1st and 99th percentiles of price)
   - Applied label encoding to `interest_level`
   - Generated polynomial features (degree up to 10) to increase model complexity and variance

2. **Models Tested**
   - Linear Regression (with polynomial features)
   - Decision Tree Regressor
   - Naive baselines (mean / median)

3. **Evaluation**
   - Compared MAE and RMSE on both training and test sets
   - Analyzed sensitivity to outliers and model overfitting

## Key Findings

| Model              | Train MAE | Test MAE | Train RMSE | Test RMSE   |
|--------------------|-----------|----------|------------|-------------|
| Linear (poly 10)   | 721.26    | 950.92   | 1031.27    | **16218.31** |
| Decision Tree      | 721.26    | 724.45   | 1031.27    | 1039.38      |
| Naive Mean         | 1136.79   | 1143.28  | 1597.76    | 1597.38      |
| Naive Median       | 1084.31   | 1090.66  | 1643.95    | 1644.91      |

### Observations

- **Linear Regression** with high-degree polynomial features overfits significantly:  
  RMSE explodes on the test set, while MAE increases only moderately.  
  This clearly shows RMSE's extreme sensitivity to large errors caused by overfitting.

- **Decision Tree** generalizes much better, with both metrics staying close between train and test.

- **Naive models** serve as baselines - their RMSE and MAE are similar, as expected for simple constant predictions.

## Conclusion

> **RMSE is more sensitive to outliers and large errors than MAE.**  
> When models produce rare but very wrong predictions (e.g., due to overfitting), RMSE penalizes them heavily, while MAE remains more robust.

This project empirically confirms the theoretical property of $l_2$ vs $l_1$ norms in a practical regression setting.

## License

This project is for educational purposes only. The dataset is subject to Kaggle's terms of use.