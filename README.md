# 📈 Simple Linear Regression and Model Evaluation

Predicting placement packages using **Linear Regression** and analyzing model performance with different evaluation metrics.

---

## 🚀 Model

```python
model = LinearRegression()
model.fit(x_train, y_train)

y_pred = model.predict(x_test)
```

---

## 📊 Regression Equation

```text
Package = 0.5743 × CGPA - 1.0270
```

| Parameter     | Value   |
| ------------- | ------- |
| Slope (m)     | 0.5743  |
| Intercept (b) | -1.0270 |

---

## 🎯 Model Performance

| Metric      | Score  |
| ----------- | ------ |
| R² Score    | 0.7731 |
| Adjusted R² | 0.7608 |
| MSE         | 0.0842 |
| RMSE        | 0.2901 |
| MAE         | 0.2315 |

---

## 🧪 Experiment 1 — Random Feature

```python
new_df['random_feature'] = np.random.random(200)
```

| Metric      | Score  |
| ----------- | ------ |
| R² Score    | 0.7739 |
| Adjusted R² | 0.7617 |

---

## 🧪 Experiment 2 — Relevant Feature

```python
new_df['iq'] = package + noise
```

| Metric      | Score  |
| ----------- | ------ |
| R² Score    | 0.8153 |
| Adjusted R² | 0.8053 |

---

## 📌 Concepts Covered

* Linear Regression
* Train-Test Split
* Prediction
* Regression Line
* MSE
* RMSE
* MAE
* R² Score
* Adjusted R²
* Feature Impact Analysis

---

## 🛠 Tech Stack

`Python` `NumPy` `Pandas` `Matplotlib` `Scikit-Learn`

---

## 👨‍💻 Author

**Raj**
B.Tech CSE (AI & ML)
