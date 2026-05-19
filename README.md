# 🎓 Student Final Grade Predictor

## Overview
An end-to-end regression project to predict a student's final grade (G3) based on
academic performance, social factors, and family background.

## Dataset
- **Source:** UCI Student Performance Dataset (Mathematics)
- **Size:** 395 students, 33 features
- **Target:** `G3` — Final period grade (0–20)
- **Features:** Parental education, study time, failures, absences, 
  internet access, romantic relationship, school support, and more

## Approach
1. **EDA** — Grade trend analysis (G1→G2→G3), distribution plots, 
   correlation heatmap (filtered |r| > 0.6)
2. **Preprocessing** — IQR outlier clipping (absences), one-hot encoding, StandardScaler
3. **Modeling** — Benchmarked 6 models across linear and ensemble families
4. **Deployment** — Interactive prediction UI built with Gradio

## Results
| Model | RMSE | MAE | R² |
|---|---|---|---|
| Linear Regression | 2.25 | 1.53 | 0.780 |
| Ridge Regression | 2.25 | 1.53 | 0.780 |
| Lasso Regression | 2.09 | 1.33 | 0.811 |
| Random Forest | 1.78 | 1.11 | **0.862** |
| Gradient Boosting | 1.78 | 1.09 | **0.862** |
| XGBoost | 2.08 | — | 0.811 |

## Tools
`Python` `Scikit-learn` `XGBoost` `Gradio` `Pandas` `Seaborn` `Matplotlib` `Joblib`
