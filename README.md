# Linear Regression for Machine Learning

## Overview
This project demonstrates **simple linear regression** applied to a
real-world robotics scenario: predicting how long a laboratory mobile
robot takes to travel a given path.

## Scenario
A laboratory mobile robot moves at a roughly constant speed. Because
speed is nearly constant, travel time grows in direct proportion to the
distance covered, which makes this an ideal case for a linear model.

## Model
The relationship is modeled as:

    Time_s = β0 + β1 × Distance_m

- **β1 (slope):** time per meter, i.e. the inverse of the robot's average speed
- **β0 (intercept):** fixed overhead such as startup, braking, or turning delay

## What This Project Covers
- Loading and exploring the dataset
- Visualizing the Distance vs. Time relationship
- Splitting data into training and test sets
- Training a linear regression model with scikit-learn
- Evaluating with MAE, MSE, RMSE, and R²
- Plotting the fitted regression line
- Predicting travel time for new distances

## Tech Stack
Python, NumPy, Pandas, Matplotlib, scikit-learn
