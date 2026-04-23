# Predicting Readmission Rate for Diabetic Patients Using Machine Learning

**UC Berkeley MIDS — DS 207 Final Project**  
Colin Frishberg · Terra Jiang · Rahil Sharma · Sai Sriya Mudigonda

---

## Project Overview

This project applies machine learning to predict 30-day hospital readmission for diabetic patients using the UCI Diabetes 130-US Hospitals dataset. We explored and compared multiple modeling approaches — including Logistic Regression, Random Forest, XGBoost, and a custom Transformer architecture — with a focus on data preprocessing, feature selection, and model interpretability.

The pipeline covers end-to-end data preparation, exploratory analysis, model training and tuning, and cross-model performance comparison.

---

## Models

- Logistic Regression (baseline)
- Random Forest
- XGBoost
- Transformer (deep learning)

---

## Repository Structure

```
.
├── data/
│   └── feature_selection_info.json
├── notebooks/
│   ├── colin_dp.ipynb               # Alternative data processing
│   ├── colin_viz_transformer.ipynb  # Visualizations & Transformer model
│   ├── rahil_dp_baseline.ipynb      # Data processing & logistic baseline
│   ├── sriya_eda_comparison.ipynb   # EDA & cross-model comparison
│   └── terra_tf_rf_xgb.ipynb        # Random Forest & XGBoost models
├── results/                         # Saved models and evaluation outputs
├── final_project_report.pdf
├── final_project_slides.pdf
└── requirements.txt
```

---

## Execution Order

1. `rahil_dp_baseline.ipynb` — data splits + baseline model
2. `colin_dp.ipynb` — alternative data processing for the transformer
3. `colin_viz_transformer.ipynb` — visualizations + transformer model
4. `terra_tf_rf_xgb.ipynb` — Random Forest & XGBoost models
5. `sriya_eda_comparison.ipynb` — EDA + feature importance across all models
