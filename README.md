# Appliance Energy Usage Prediction

Machine learning project focused on predicting household appliance energy consumption using environmental, weather, and time-based features.

## Overview

This project compares multiple regression models to predict appliance energy usage and evaluates their performance using standard regression metrics.

The workflow includes:

- Data preprocessing
- Feature engineering
- Time-based feature extraction
- Training multiple regression models
- Model evaluation
- Performance comparison

## Feature Engineering

Time-based features were extracted from the original timestamp, including:

- `Hour`
- `Month`
- `Day`
- `NSM`
- `Day_of_week`
- `WeekStatus`
- `Season`
- `Hour_sin`
- `Hour_cos`

Additional preprocessing was performed to remove irrelevant features before model training.

## Models

The following models were trained and evaluated:

- Linear Regression
- Support Vector Regression (SVR)
- Random Forest
- XGBoost
- Extra Trees

## Results

| Model | RMSE | MAE |
|---|---:|---:|
| Linear Regression | 90.90 | 51.95 |
| SVR | 91.46 | 36.23 |
| Random Forest | 64.93 | 30.56 |
| XGBoost | 66.36 | 31.81 |
| **Extra Trees** | **62.59** | **28.43** |

Extra Trees achieved the best performance, with the lowest RMSE and MAE of all models tested.

## Evaluation Metrics

- **RMSE** — measures prediction error while placing greater weight on larger errors.
- **MAE** — measures the average absolute difference between predicted and actual values.
- **R²** — measures how much of the variation in appliance energy consumption is explained by the model.

## Conclusion

The results show that ensemble tree-based models significantly outperformed the linear baseline. Among the models tested, **Extra Trees performed best**, achieving an RMSE of **62.59** and an MAE of **28.43**.
