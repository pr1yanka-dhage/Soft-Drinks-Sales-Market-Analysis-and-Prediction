# 🥤 Soft Drinks Sales Prediction

## 📖 Overview

This project predicts **daily soft drink sales (Liters)** based on **temperature (°C)** using **Machine Learning models**. The dataset contains **5 years (2018–2022)** of daily sales records.

We trained and evaluated **Linear Regression (LR)** and **XGBoost Regressor (XGB)** models to understand the relationship between weather and drink sales. 🌞🥤

---

## 📂 Dataset

* **File**: `soft_drinks_sales_v6.csv`
* **Rows**: 1826
* **Columns**:

  * 📅 `Date`
  * 🥤 `Sell_per_Day_Liters`
  * 🌡️ `Temperature_Celsius`

✅ No missing values
✅ Continuous data from **2018-01-01 → 2022-12-31**

---

## ⚙️ Workflow

1. 📥 Load and explore dataset
2. 🔍 Check correlations and descriptive stats
3. ✂️ Split dataset (70% Train / 30% Test)
4. 🤖 Train models:

   * Linear Regression
   * XGBoost Regressor
5. 📊 Evaluate models (MSE, R² Score)
6. 🎨 Visualizations:

   * Heatmap Correlation
   * Actual vs Predicted (scatter & line plots)
   * Model Performance Bar Plot
7. 🔮 Predictive system for new inputs

---

## 📈 Results

### 🔹 Linear Regression

* Train R²: **0.70**
* Test R²: **0.72**
* Test MSE: **85.45**

### 🔹 XGBoost Regressor

* Train R²: **0.87**
* Test R²: **0.71**
* Test MSE: **92.49**

👉 **Observation**:

* Linear Regression performed **slightly better** on test data.
* XGBoost fit training data well but had **marginally lower test performance** (possible slight overfitting).

---

## 📊 Visualizations

* 🔵 Heatmap: Correlation between sales & temperature (0.88 strong positive correlation)
* 📉 Scatter plots: Actual vs Predicted (Train/Test)
* 📏 Overlap plots: Actual vs Predicted values
* 🟩 Bar Plot: Model scores comparison

---

## 🚀 Usage

```python
import numpy as np
from xgboost import XGBRegressor

# Example: Predict sales for 40°C
temperature = 40
test_arr = np.asarray(temperature).reshape(1, -1)

model = XGBRegressor()
model.fit(X_train, Y_train)  # Assuming training is done before

prediction = model.predict(test_arr)
print(f"Temperature is {temperature}°C today, predicted soft drinks sell is: {prediction[0]:.2f} Liters.")
```

💡 Example Output:

```
Temperature is 40.00 C today, predicted soft drinks sell is: 163.71 Liters.
```

---

## 📦 Dependencies

* 🐼 pandas
* 🔢 numpy
* 📊 matplotlib
* 🎨 seaborn
* 🤖 scikit-learn
* ⚡ xgboost

---

## 📝 Conclusion

* Temperature strongly influences **soft drink sales**.
* Both LR & XGB are effective, but **Linear Regression slightly edges out** for this dataset.
* This pipeline can be extended to **real-time sales forecasting systems** for beverage companies. 🍹📈
