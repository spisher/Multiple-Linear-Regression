# Multiple Linear Regression
## Overview

This project demonstrates Multiple Linear Regression using scikit-learn.
The model learns how multiple independent features—area, rooms, and age—influence a dependent variable (price).
It then predicts the price of a new house based on these features.

## Libraries Used

NumPy – numerical arrays

Pandas – data management and DataFrame handling

Matplotlib – data visualization

Scikit-learn – building and evaluating the ML model

## Steps

Prepare the dataset (area, rooms, age, price).

Split features (X) and target (y).

Train a LinearRegression() model using fit().

Predict prices for the training data.

Evaluate the model with MSE and R² Score.

Predict the price of a new house using model.predict().

## Output

Blue scatter points → actual data

Red line → perfect prediction reference

Example console output:

Coefficients: [2.53  8.10  -3.45]  
Intercept (b): 50.6  
Mean Squared Error:  XX.XX  
R² Score:  0.98  
Predicted price (×1000 $):  310.5

## Purpose

To understand how multiple features collectively affect a target variable and how a machine-learning model can generalize this relationship for new predictions.