# Multiple Linear Regression – House Price Prediction

## Project Overview

This project demonstrates **Multiple Linear Regression** using Python and the `house_prices_practice.csv` dataset.

The model uses multiple house-related features to predict the **SalePrice** of a house.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## Dataset

The dataset contains house-related information such as:

* OverallQual
* GrLivArea
* GarageCars
* TotalBsmtSF
* YearBuilt
* FullBath
* BedroomAbvGr
* LotArea
* SalePrice

## Features Used

The following independent variables are used for prediction:

```text
OverallQual
GrLivArea
GarageCars
TotalBsmtSF
YearBuilt
FullBath
BedroomAbvGr
LotArea
```

### Target Variable

```text
SalePrice
```

## Steps Performed

1. Load the dataset.
2. Perform initial data analysis.
3. Check missing values and duplicate records.
4. Handle missing values and duplicates.
5. Select relevant features.
6. Split the dataset into **80% training and 20% testing** data.
7. Build a Multiple Linear Regression model.
8. Train the model.
9. Display coefficients and intercept.
10. Predict house prices.
11. Calculate the **R² Score**.
12. Compare actual and predicted values.
13. Visualize Actual vs Predicted house prices.

## Multiple Linear Regression

The model predicts house prices using multiple independent variables.

```text
SalePrice = b0 + b1X1 + b2X2 + b3X3 + ... + bnXn
```

Where:

* `b0` = Intercept
* `b1, b2, ... bn` = Coefficients
* `X1, X2, ... Xn` = Independent variables

## Model Evaluation

The model is evaluated using the:

### R² Score

R² Score indicates how well the independent variables explain the variation in the target variable.

A value closer to **1** indicates better model performance.

## Visualization

An **Actual vs Predicted** scatter plot is used to compare the actual house prices with the prices predicted by the model.

## Conclusion

The project demonstrates how Multiple Linear Regression can be used to predict house prices using multiple features. The model is trained using an 80:20 train-test split, and its performance is evaluated using the R² Score.
