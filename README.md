# 🏡 Robust Regression Engine

> *A robust supervised learning pipeline for intelligent house price prediction using regularization, cross-validation, tree-based regression, and ensemble learning.*

---

<div align="center">

![Python](https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

</div>

---

# 📌 Project Overview

This project develops a **robust regression framework** for predicting real estate prices using advanced supervised learning techniques. The pipeline focuses on:

- Regularization techniques  
- Cross-validation strategies  
- Tree-based ensemble models  
- Bias-variance diagnostics  
- Overfitting control  
- Model generalization  

The project evaluates how different regression models behave under real-world pricing conditions and identifies the most stable and accurate approach for house price estimation.

---

# 🎯 Objectives

✅ Apply Ridge (L2) and Lasso (L1) regularization  
✅ Compare multiple cross-validation strategies  
✅ Evaluate linear vs non-linear regressors  
✅ Control overfitting and improve generalization  
✅ Identify the best-performing regression model  
✅ Generate business-driven pricing insights  

---

# 📊 Dataset Information

### 📁 Dataset
[HousePrice_Dataset.csv](./HousePrice_Dataset.csv)

### 📌 Dataset Characteristics
- ~3800 real estate records
- Structured housing and location attributes
- Real-world style pricing variables

### 🔑 Features Used

| Feature | Description |
|---|---|
| `area_sqft` | Property area in square feet |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `location_score` | Quality score of location |
| `property_age` | Property age in years |
| `distance_city_km` | Distance from city center |
| `near_school` | Nearby school availability |
| `near_metro` | Nearby metro availability |
| `crime_rate_index` | Crime index of locality |
| `sale_year` | Year of sale |

### 🎯 Target Variable
`house_price_inr`

---
# 🔍 Exploratory Data Analysis (EDA)

## 📌 Feature Correlation Heatmap

![Correlation Heatmap](./images/correlation_heatmap.png)

### 📖 Interpretation
- `area_sqft` shows the strongest positive correlation with house price
- `location_score` significantly impacts valuation
- `distance_city_km` negatively affects property price

---

## 📈 Feature Relationships with House Price

![Feature Relationships](./images/feature_vs_price.png)

### 📖 Key Insights
- Larger houses generally command higher prices
- Premium locations increase valuation substantially
- Greater distance from city lowers market value

---

# ⚙️ Regularized Linear Models

## 🔹 Ridge vs Lasso — Alpha Tuning

![Alpha Tuning](./images/alpha_tuning.png)

### 📖 Interpretation
- Ridge remained stable across alpha values
- Lasso performed implicit feature selection
- Regularization reduced overfitting risk

---

# 🔄 Cross-Validation Strategies

## 📊 Cross-Validation Comparison

![CV Comparison](./images/cv_comparison.png)

### 📖 Interpretation
- K-Fold produced the most stable performance
- Time Series Split reflected temporal drift in pricing

---

# 🌳 Tree-Based Regression Models

## 🌲 Random Forest Feature Importance

![Random Forest Importance](./images/rf_feature_importance.png)

### 📖 Interpretation
- `area_sqft` emerged as the dominant predictor
- `location_score` remained highly influential

---

# 📊 Model Comparison & Evaluation

## 🧠 Test Set Performance

![Model Comparison](./images/model_comparison.png)

### 📖 Key Findings

| Model | Test R² | Performance |
|---|---|---|
| Ridge Regression | 0.9153 | Strong & Stable |
| Lasso Regression | 0.9153 | Stable + Feature Selection |
| Decision Tree | 0.9030 | Slight Overfitting |
| Random Forest | **0.9274** | 🏆 Best Overall |
| SVR (RBF) | -0.0001 | Poor Performance |

---

# ⚖️ Bias-Variance Diagnostic

## 📊 Train vs Test R²

![Bias Variance](./images/train_vs_test_r2.png)

### 📖 Interpretation
- Ridge and Lasso showed minimal train-test gap
- Random Forest achieved best bias-variance balance

---

# 🎯 Actual vs Predicted Analysis

## 🌲 Decision Tree vs Random Forest

![Prediction Scatter](./images/tree_comparison_scatter.png)

### 📖 Interpretation
- Random Forest predictions aligned more closely with actual values
- Ensemble averaging improved predictive consistency

---

# 🏆 Best Performing Model

| Model | Reason |
|---|---|
| 🌲 Random Forest Regression | Highest Test R² + Lowest RMSE + Best Generalization |

### ✅ Why Random Forest Won
- Ensemble averaging reduced variance
- Captured complex non-linear relationships
- More stable predictions on unseen data
- Better resistance to overfitting

---

# 💼 Business Interpretation

📌 Larger properties significantly increase price  
📌 Premium locations create higher market value  
📌 Distance from city negatively impacts valuation  
📌 Safer neighbourhoods attract higher pricing  
📌 The model supports intelligent property valuation and investment analysis  

---

# 📂 Project Structure

```
Robust_Regression_Engine/
│
├── data/
│   └── HousePrice_Dataset.csv
│
├── images/
│   ├── alpha_tuning.png
│   ├── coefficient_comparison.png
│   ├── correlation_heatmap.png
│   ├── cv_comparison.png
│   ├── dt_depth_analysis.png
│   ├── feature_vs_price.png
│   ├── model_comparison.png
│   ├── residual_analysis.png
│   ├── rf_feature_importance.png
│   ├── target_distribution.png
│   ├── train_vs_test_r2.png
│   └── tree_comparison_scatter.png
│
├── notebooks/
│   └── robust_regression_engine.ipynb
│
├── reports/
│   └── theory_report.pdf
│
└── README.md
```

---

# 🚀 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- Jupyter Notebook

---

# ▶️ How to Run

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/Robust_Regression_Engine.git
```

### 2️⃣ Open Jupyter Notebook

```bash
jupyter notebook
```

### 3️⃣ Run the Notebook

Execute all cells sequentially to reproduce:
- EDA
- Model Training
- Hyperparameter Tuning
- Cross-Validation
- Evaluation
- Visualizations

---

# 🧠 Key Takeaways

✅ Regularization effectively controls overfitting  
✅ Cross-validation is critical for reliable evaluation  
✅ Ensemble learning improves prediction stability  
✅ Random Forest delivered the strongest generalization  
✅ Feature engineering and tuning greatly impact performance  

---

# 📌 Conclusion

The project successfully demonstrates how combining regularization, robust validation techniques, and ensemble learning produces a reliable and production-ready house price prediction system.

Among all evaluated models, **Random Forest Regression** achieved the best overall performance with the highest predictive accuracy and strongest generalization capability.

---

# 📎 Project Files

| File | Description |
|---|---|
| [robust_regression_engine.ipynb](./robust_regression_engine.ipynb) | Complete project notebook |
| [HousePrice_Dataset.csv](./HousePrice_Dataset.csv) | Dataset used for training |
| [theory_report.pdf](./theory_report.pdf) | Final theory and analysis report |
| [README.md](./README.md)| Project documentation |

---

# 👩‍💻 Author

## **Paree G. Sojitra**

> *Transforming raw data into intelligent pricing intelligence through machine learning.* ✨

---