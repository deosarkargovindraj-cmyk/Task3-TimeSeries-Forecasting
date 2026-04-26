 Time Series Forecasting for Sales Data

# Project Overview
This project focuses on forecasting future sales using historical time-stamped sales data. Time series forecasting helps businesses predict upcoming demand, improve inventory planning, and make data-driven decisions.

Two forecasting models were implemented and compared:

- SARIMA (Seasonal AutoRegressive Integrated Moving Average)
- Prophet by Meta

The project also evaluates model performance using standard error metrics and generates a 3-month future forecast.

---

# Objectives

- Preprocess time-stamped sales data
- Perform exploratory analysis on sales trends
- Build SARIMA forecasting model
- Build Prophet forecasting model
- Compare model accuracy using RMSE and MAE
- Generate 3-month future sales forecast
- Visualize historical and predicted sales trends

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Prophet
- Scikit-learn
- Google Colab

 # Dataset

A sample sales dataset containing:

- Date
- Sales Amount

365 days of historical daily sales data were used for training and testing.

# Models Implemented

# 1. SARIMA Model
Used for handling seasonality and trends in time series data.

# 2. Prophet Model
Developed by Meta for accurate business forecasting with minimal tuning.

---

# Evaluation Metrics

The following metrics were used:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

These metrics help compare prediction accuracy of both models.

---

# Forecast Output

The final model generates future sales predictions for the next 90 days (3 months).

---

# Project Output Includes

- Historical Sales Graph
- Forecast Graph
- Error Comparison
- Future Prediction Table

---

# Files Included

- Task3_TimeSeries_Forecasting.ipynb
- sales_data.csv
- README.md

---

# Conclusion

This project demonstrates practical implementation of machine learning and statistical forecasting models for business sales prediction. It is useful for retail, e-commerce, and inventory management industries.

---

# Author
Govindraj Deosarkar
