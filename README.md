# Fertilizer Recommendation System using Machine Learning

## Overview
An end-to-end data analysis and multi-class classification pipeline designed to recommend optimal fertilizers based on soil nutrient composition and environmental conditions. By analyzing 8,000 agricultural records across varying crop and soil types, this project automates fertilizer selection to support precision farming and improved crop yield.

## Dataset & Features
- **Source:** Crop and Soil Dataset (`data_core.csv` — 8,000 rows, 9 features)
- **Environmental Inputs:** Temperature, Humidity, and Soil Moisture
- **Soil & Crop Attributes:** Soil Type, Crop Type, Nitrogen (N), Potassium (K), and Phosphorous (P)
- **Target Variable:** `Fertilizer Name`

## Workflow & Methodology
1. **Data Preprocessing:** Performed missing-value and duplicate checks, validated feature distributions, and cast categorical columns (`Soil Type`, `Crop Type`, `Fertilizer Name`) to optimized category types.
2. **Exploratory Data Analysis (EDA):** Visualized soil frequency distributions, crop-wise moisture averages, soil-level nitrogen quartiles, and kernel density estimates (KDE) across all numerical features.
3. **Model Training & Evaluation:** Structured for comparative multi-class classification using ensemble and gradient-boosted algorithms (`XGBoost`, `LightGBM`, `CatBoost`, `Random Forest`, `Gradient Boosting`) evaluated via Accuracy, Precision, Recall, F1-Score, and ROC-AUC.

## Tech Stack
`Python` • `Pandas` • `NumPy` • `Matplotlib` • `Seaborn` • `Scikit-Learn` • `XGBoost` • `LightGBM` • `CatBoost`
