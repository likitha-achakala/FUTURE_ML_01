# Sales Forecasting using Machine Learning

## Project Overview
This project predicts future sales using machine learning techniques. Historical retail sales data is analyzed to identify patterns and forecast future sales. Multiple machine learning models are trained and compared to determine the best performing model.

---

## Objective
The main objective of this project is to build a machine learning model that can accurately predict future sales using historical order data. Sales forecasting helps businesses plan inventory, manage supply chains, and optimize marketing strategies.

---

## Dataset
The dataset contains retail sales information including:

- Order Date
- Customer Details
- Product Information
- Region and Location
- Sales Values

Total records: **9800 rows**  
Total columns: **18 columns**

The **Order Date** column is used to generate time-based features for forecasting.

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost

---

## Feature Engineering

Time-based features were extracted from the order date:

- Year
- Month
- Day
- Day of Week
- Week of Year

These features help the machine learning models learn seasonal and time-based sales patterns.

---

## Machine Learning Models Used

The following models were trained and compared:

1. Linear Regression
2. Random Forest Regressor
3. XGBoost Regressor

Each model was evaluated using multiple performance metrics.

---

## Model Evaluation Metrics

The models were evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score

The model with the **lowest RMSE value** was selected as the best model.

---

## Visualizations

### Sales Trend Graph
Shows how sales change over time.

![Sales Trend](images/sales_trend.png)

### Prediction Graph
Compares actual sales values with predicted sales values.

![Prediction Graph](images/prediction_graph.png)


---

## Model Comparison

The project generates a model comparison report containing performance metrics for all models.

Example structure:

| Model | MAE | RMSE | R² |
|------|------|------|------|
| Linear Regression | - | - | - |
| Random Forest | - | - | - |
| XGBoost | - | - | - |

The results are saved in:

model_comparison.csv

---

## Future Sales Forecast

The trained model predicts sales for future dates.

Example output:

| Date | Predicted Sales |
|------|----------------|
| 2019-01-01 | 179.22 |
| 2019-01-02 | 178.97 |
| 2019-01-03 | 178.71 |

The predictions are saved in:

future_sales_forecast.csv

---

## Project Structure

```
FUTURE_ML_01
│
├── data
│   └── train.csv
│
├── notebook
│   └── sales_forecasting.ipynb
│
├── images
│   ├── sales_trend.png
│   ├── prediction_graph.png
│   └── feature_importance.png
│
├── model_comparison.csv
├── future_sales_forecast.csv
│
└── README.md
```

---

## Conclusion

This project demonstrates how machine learning models can be applied to forecast sales using historical retail data. By comparing multiple models and selecting the best one, the project provides a reliable method for predicting future sales trends.

---

## Author

Achakala Venkata Sai Likitha