# House Price Prediction using Machine Learning

## Overview
This project implements a supervised machine learning pipeline to predict house prices using selected influential features from a structured housing dataset.

The objective is to build a clean, reproducible regression workflow including preprocessing, model training, and performance evaluation.

---

## Dataset
- Dataset: Housing dataset (Ames-style structure)
- Target Variable: `SalePrice`
- Total records: ~1400+
- Features used: Selected numerical and categorical predictors

---

## Selected Features
The following business-relevant features were used:

- OverallQual (Overall material quality)
- GrLivArea (Above ground living area)
- GarageCars (Garage capacity)
- TotalBsmtSF (Basement area)
- FullBath (Number of full bathrooms)
- YearBuilt (Construction year)
- LotArea (Lot size)
- Neighborhood (Location category)

These features were chosen based on domain relevance and strong correlation with house prices.

---

## Methodology

### 1. Data Preprocessing
- Missing values handled using median (numerical) and most frequent (categorical)
- Categorical encoding using One-Hot Encoding
- Feature scaling using StandardScaler
- All preprocessing implemented inside a Scikit-learn Pipeline to prevent data leakage

### 2. Model Training
Two regression models were implemented:

- Linear Regression (baseline model)
- Random Forest Regressor (ensemble model)

### 3. Evaluation Metrics
Models were evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

RMSE is particularly important in price prediction as it penalizes larger errors more heavily.

---

## Results
The Random Forest Regressor achieved improved performance compared to Linear Regression, indicating better handling of non-linear relationships in the dataset.

Both models demonstrated strong predictive capability with meaningful R² scores.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

---

## Key Learning Outcomes
- Implemented end-to-end regression pipeline
- Applied proper feature selection strategy
- Prevented data leakage using pipeline-based preprocessing
- Compared baseline and ensemble regression models
- Interpreted regression performance metrics correctly

---

## Conclusion
This project demonstrates a structured and industry-aligned regression workflow suitable for real-world housing price prediction problems. The use of pipeline-based preprocessing ensures reproducibility and professional ML practice.
