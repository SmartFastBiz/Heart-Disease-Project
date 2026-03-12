# ❤️ Heart Disease Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-orange?logo=jupyter)
![Libraries](https://img.shields.io/badge/Libraries-pandas%20%7C%20seaborn%20%7C%20matplotlib-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A comprehensive **Exploratory Data Analysis (EDA)** of a heart disease dataset modeled after the [UCI Cleveland Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease). This project demonstrates data wrangling, statistical analysis, and visualization skills using Python.

---

## 📌 Project Overview

Heart disease is the leading cause of death worldwide. Early identification of at-risk patients using clinical features can significantly improve outcomes. This project explores which patient characteristics are most associated with heart disease through rigorous EDA.

**Dataset:** 303 patients, 13 clinical features + 1 target variable
**Target:** Binary — 1 = Heart disease present, 0 = No heart disease
**Class Balance:** 54% No Disease / 46% Heart Disease (well-balanced)

---

## 📁 Project Structure

```
heart-disease-eda/
│
├── data/
│   └── heart_disease.csv        # Dataset (303 rows × 14 columns)
│
├── notebooks/
│   └── heart_disease_eda.ipynb  # Main EDA notebook
│
├── images/
│   ├── fig1_dataset_overview.png
│   ├── fig2_continuous_distributions.png
│   ├── fig3_categorical_features.png
│   ├── fig4_correlation_heatmap.png
│   ├── fig5_bivariate_analysis.png
│   └── fig6_feature_importance.png
│
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Features

| Feature | Description | Type |
|---|---|---|
| `age` | Age in years | Continuous |
| `sex` | 1 = Male, 0 = Female | Categorical |
| `cp` | Chest pain type (0–3) | Categorical |
| `trestbps` | Resting blood pressure (mmHg) | Continuous |
| `chol` | Serum cholesterol (mg/dl) | Continuous |
| `fbs` | Fasting blood sugar > 120 mg/dl (1 = True) | Categorical |
| `restecg` | Resting ECG results (0–2) | Categorical |
| `thalach` | Maximum heart rate achieved | Continuous |
| `exang` | Exercise induced angina (1 = Yes) | Categorical |
| `oldpeak` | ST depression induced by exercise vs rest | Continuous |
| `slope` | Slope of peak exercise ST segment (0–2) | Categorical |
| `ca` | Number of major vessels colored by fluoroscopy (0–3) | Ordinal |
| `thal` | Thalassemia type (0–3) | Categorical |
| `target` | Heart disease diagnosis (1 = Disease, 0 = No disease) | **Target** |

---

## 🔍 Key Findings

### Top Predictors of Heart Disease

| Feature | Correlation | Insight |
|---|---|---|
| **Max Heart Rate (thalach)** | Strong (-) | Lower max HR strongly associated with disease |
| **ST Depression (oldpeak)** | Strong (+) | Higher values indicate myocardial stress |
| **Exercise Angina (exang)** | Strong (+) | Exercise-induced pain nearly doubles disease risk |
| **Chest Pain Type (cp)** | Moderate | Typical angina counterintuitively shows high disease rate |
| **# Major Vessels (ca)** | Moderate (+) | More blocked vessels → higher disease likelihood |

### Selected Visualizations

**Feature Distributions by Disease Status**
![Feature Distributions](images/fig2_continuous_distributions.png)

**Categorical Features vs Target**
![Categorical Analysis](images/fig3_categorical_features.png)

**Correlation Heatmap**
![Correlation Heatmap](images/fig4_correlation_heatmap.png)

**Feature Importance**
![Feature Importance](images/fig6_feature_importance.png)

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/heart-disease-eda.git
cd heart-disease-eda
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch the notebook

```bash
jupyter notebook notebooks/heart_disease_eda.ipynb
```

---

## 🛠️ Tech Stack

- **Python 3.8+**
- **pandas** — Data manipulation and analysis
- **NumPy** — Numerical computing
- **Matplotlib** — Core plotting library
- **Seaborn** — Statistical data visualization
- **Jupyter Notebook** — Interactive development environment

---

## 📝 Next Steps

This EDA sets the foundation for further work:

- [ ] Feature engineering (interaction terms, normalization)
- [ ] Predictive modeling (Logistic Regression, Random Forest, XGBoost)
- [ ] Model evaluation (ROC-AUC, precision-recall curves)
- [ ] SHAP explainability for individual predictions
- [ ] Streamlit dashboard deployment

---

## 📚 References

- [UCI Machine Learning Repository — Heart Disease Dataset](https://archive.ics.uci.edu/ml/datasets/heart+Disease)
- Detrano, R., et al. (1989). *International application of a new probability algorithm for the diagnosis of coronary artery disease.* American Journal of Cardiology.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

*Made with ❤️ for data science*
