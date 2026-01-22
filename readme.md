# Medical Insurance Cost Predictor

An end-to-end Machine Learning project predicting annual insurance charges using Supervised Learning.

## 📈 Results
- **Initial Linear Model (Baseline):** MAE ~$4,187 | R² ~0.75
- **Improved Polynomial Model (Degree 2):** MAE $3,068.80 | R² 0.8219

## 🛠️ Tech Stack
- **Python** (Virtual Environment)
- **Scikit-Learn** (Modeling & Preprocessing)
- **Pandas** (Data Manipulation)
- **Matplotlib** (Visualization)

## 💡 Key Insights
- Identified **underfitting** in the baseline model through Train/Test error analysis.
- Solved the underfitting by implementing **Polynomial Features**, capturing the non-linear relationship between BMI, Smoking, and Age.