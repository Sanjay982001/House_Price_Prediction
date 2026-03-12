# House Price Prediction

just a small project where i tried to predict house prices using the california housing dataset from sklearn. Mainly wanted to compare a few regression models and see how they do.

---

## what i did

loaded the california housing data, did some basic EDA to understand the features, added two new features i thought might help, then trained three models and compared results.

---

## dataset

california housing dataset (comes built-in with sklearn). has stuff like median income, house age, average rooms, population, location etc. target variable is median house value in 100k USD.

---

## steps

- explored the data, checked for nulls, looked at distributions
- plotted a correlation heatmap to see what features are actually useful (median income had the strongest relationship with price)
- created two extra features — rooms per person and bedrooms ratio
- split into train/test, scaled the features
- trained linear regression, ridge, and lasso and compared RMSE and R2
- ridge did slightly better so i used that for the final plots

---

## models compared

| model | notes |
|---|---|
| Linear Regression | baseline |
| Ridge | best results, used alpha=1.0 |
| Lasso | similar to ridge but slightly worse here |

---

## results

ridge regression gave the best performance. the actual vs predicted plot looked decent, predictions were mostly close to the diagonal. residuals were roughly centered around 0 which is a good sign.

---

## libraries used

- pandas, numpy
- matplotlib, seaborn
- scikit-learn

---

## how to run

open the notebook and run all cells. dataset downloads automatically through sklearn so no need to get anything manually.

```bash
jupyter notebook 01_house_price_prediction.ipynb
```

---

nothing groundbreaking here, just good practice with regression and feature engineering.
