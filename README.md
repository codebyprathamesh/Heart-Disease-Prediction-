# ❤️ Heart Disease Prediction using Machine Learning

## 📌 Overview
This project predicts whether a patient has heart disease or not 
using clinical features. Built using Python with a complete 
ML pipeline including EDA, preprocessing, and model comparison.

## 📊 Dataset
- Source: Kaggle — Heart Disease Train-Test Dataset
- Rows: 1025 patients
- Columns: 14 features + 1 target

## 🔍 EDA Insights
- Heart disease patients mostly aged 50-60
- Females have higher heart disease % than males
- Lower max heart rate associated with heart disease
- Counterintuitive correlations likely due to treatment bias
- Dataset is slightly imbalanced

## ⚙️ Preprocessing
- Outlier handling (capping with IQR and percentile method)
- One-Hot Encoding for nominal columns
- Standard Scaling for numerical columns
- Feature mapping for binary columns

## 🤖 Models Compared
| Model | Accuracy |
|-------|----------|
| Logistic Regression | 85.71% |
| Random Forest | 93.37% |
| XGBoost | 97.96% |

## ✅ Best Model
**XGBoost** — 97.96% accuracy
- Train Accuracy: 98.47%
- Test Accuracy: 97.96%
- No overfitting confirmed ✅

## 🛠️ Tech Stack
- Python
- Pandas, NumPy
- Seaborn, Matplotlib
- Scikit-learn
- XGBoost

## 📁 Files
- `Heart_Disease.ipynb` — Main notebook
- `HeartDiseaseTrain-Test.csv` — Dataset

## 🚀 How to Run
1. Clone the repo
2. Install requirements: `pip install pandas numpy seaborn matplotlib scikit-learn xgboost`
3. Open `Heart_Disease.ipynb` in Jupyter
4. Run all cells!
