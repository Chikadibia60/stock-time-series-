# Bitcoin Price Prediction Using Machine Learning 🚀

## Project Overview

This project uses traditional machine learning algorithms to predict the next day's Bitcoin closing price using historical cryptocurrency market data.

The objective is to learn patterns from previous market behavior and predict future Bitcoin prices while maintaining a proper time-series evaluation approach.

---

## Dataset

**Source:** Historical Bitcoin daily price data collected from Alpha Vantage API.

**Date Range:**

```
2018-05-11 to 2021-01-30
```

Features include:

- Date
- Open Price
- High Price
- Low Price
- Closing Price
- Trading Volume

Target:

```
Next Day Closing Price
```

Created using:

```python
df["target"] = df["close_USD"].shift(-1)
```

Meaning:

```
Today's market information → Tomorrow's closing price
```

---

# Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- XGBoost
- Matplotlib

---

# Machine Learning Models Tested

The following regression algorithms were evaluated:

1. Linear Regression
2. Random Forest Regressor
3. Support Vector Regression
4. K-Nearest Neighbors
5. Decision Tree Regressor
6. XGBoost Regressor

---

# Data Processing

Steps performed:

- Converted Date column into datetime format
- Sorted data chronologically
- Created target variable
- Removed missing values
- Performed an 80/20 chronological train-test split

Time-series split:

```
Past Data ---------------- Future Data

Training Set              Testing Set
```

No random shuffling was applied to avoid data leakage.

---

# Model Performance Comparison

| Model | MSE | MAE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.876432e+06 | 793.83 | 0.974646 |
| Random Forest | 1.211504e+08 | 6902.99 | -0.636933 |
| Support Vector Machine | 1.768555e+08 | 10141.25 | -1.389597 |
| KNN | 1.303270e+08 | 7640.30 | -0.760923 |
| Decision Tree | 1.216839e+08 | 7072.03 | -0.644141 |
| XGBoost | 1.261235e+08 | 7095.15 | -0.704127 |

---

# Best Performing Model 🏆

## Linear Regression

Performance:

```
R² Score: 0.974646

MAE: 793.83 USD
```

Linear Regression performed best because Bitcoin daily prices show strong short-term price continuity, allowing simple linear relationships to capture market movement effectively.

---

# Prediction Example

Actual values:

```
[9390.00,
 9518.16,
 9603.27,
 9537.80,
 9700.42,
 9931.54,
 11029.96,
 10906.27,
 11100.53,
 11099.61]
```

Predicted values:

```
[9212.40,
 9148.39,
 9401.34,
 9480.47,
 9563.52,
 9537.76,
 9686.29,
 9945.55,
 11033.37,
 10921.89]
```

The predictions closely follow the actual Bitcoin price movement.

---

# Overfitting Check

Training Score:

```
R² = 0.968592
```

Testing Score:

```
R² = 0.974646
```

The similar training and testing scores indicate that the model generalizes well and does not show signs of overfitting.

---

# Tomorrow Price Prediction

Using the trained Linear Regression model:

```
Predicted Next Closing Price:

$33,792.53
```

This prediction represents the estimated next-day closing price based on the latest available market features.

---

# Conclusion

This project demonstrates how traditional machine learning algorithms can be applied to cryptocurrency time-series forecasting.

Linear Regression achieved the best performance, showing that simple models can perform strongly when the underlying price movement follows consistent short-term trends.

Future improvements could include:

- Additional technical indicators
- Feature engineering
- More historical data
- Hyperparameter tuning
- Ensemble methods