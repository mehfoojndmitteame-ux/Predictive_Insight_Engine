# 🏠 Predictive Insight Engine – House Price Prediction

**Machine Learning | Supervised Learning | Regression Analysis**

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-orange?logo=scikitlearn)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Project Overview

Predictive Insight Engine is a Machine Learning project focused on predicting house prices using different Regression Algorithms.

The project analyzes real estate features such as house area, bedrooms, bathrooms, location score, property age, and other factors to estimate house prices.

The main objective is to understand and compare different regression techniques and identify the best-performing model.

## 🎯 Project Objectives

- Understand and analyze the dataset.
- Perform Exploratory Data Analysis (EDA).
- Implement Simple Linear Regression.
- Implement Multiple Linear Regression.
- Apply Polynomial Regression.
- Understand Gradient Descent optimization.
- Evaluate models using different performance metrics.
- Analyze Bias-Variance trade-off.
- Identify the best-performing regression model.

## 📊 Dataset Information

- Total Records: 4,200
- Input Features: 10
- Target Variable: `house_price_inr`

### Features Used

1. area_sqft
2. bedrooms
3. bathrooms
4. location_score
5. age_years
6. distance_city_km
7. lot_size_sqft
8. has_garage
9. has_pool
10. renovation_years_ago

## 🛠️ Technologies & Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- SciPy
- Jupyter Notebook

## 🤖 Machine Learning Algorithms

- Simple Linear Regression
- Multiple Linear Regression
- Polynomial Regression

### Gradient Descent Techniques

- Batch Gradient Descent
- Stochastic Gradient Descent (SGD)
- Mini-Batch Gradient Descent

## 📈 Model Performance

| Model | RMSE | R² Score |
|---|---:|---:|
| Simple Linear Regression | ₹81.8 L | 0.5625 |
| Multiple Linear Regression | ₹35.5 L | 0.9178 |
| Polynomial Regression (Degree 2) | ₹81.8 L | 0.5627 |
| Polynomial Regression (Degree 3) | ₹81.8 L | 0.5629 |

**Best Model:** Multiple Linear Regression with an R² Score of 0.9178.

## 📉 Model Evaluation

The following evaluation techniques were used:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score
- Adjusted R² Score
- Residual Analysis
- Learning Curves

## 📁 Project Structure

```text
Predictive-Insight-Engine/
│
├── Predictive_Insight_Engine.ipynb
├── RealEstate_HousePrice_Dataset_4200.csv
├── README.md
├── requirements.txt
└── screenshots/
```

## ⚙️ How to Run This Project

**1. Clone the repository**

```bash
git clone https://github.com/<your-username>/predictive-insight-engine.git
```

**2. Install dependencies**

```bash
pip install -r requirements.txt
```

**3. Open Jupyter Notebook**

```bash
jupyter notebook
```

**4. Open and run:**

`Predictive_Insight_Engine.ipynb`

## 🎓 Key Learnings

- Understanding Supervised Machine Learning.
- Difference between Simple and Multiple Linear Regression.
- Feature analysis and data visualization.
- Model training and testing.
- Gradient Descent implementation from scratch.
- Model evaluation and performance comparison.
- Bias-Variance trade-off and overfitting/underfitting.

## 🎥 Project Explanation Video

[Watch Project Explanation](https://drive.google.com/file/d/1O5BvlyUDxpHSTeFhZM_ecq_VofH5d0i0/view?usp=drive_link)

## 👨‍💻 Author

**Mehfooj Ahmad**

Aspiring Data Scientist | Python | SQL | Machine Learning | Data Analysis

---

⭐ If you find this project useful, feel free to explore and learn from it.

**Project Status: Completed**
