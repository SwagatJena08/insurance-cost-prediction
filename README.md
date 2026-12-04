<div align="center">

# 🏥 Medical Insurance Cost Prediction

**Predicting individual healthcare charges with statistical feature selection and Linear Regression**

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-EDA%20%26%20Prep-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Chi--Square%20Test-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)](https://scipy.org/)

[View Notebook](Project1-INSURANCE.ipynb) · [Repository](https://github.com/SwagatJena08/insurance-cost-prediction)

</div>

---

## 📊 At a Glance

| Metric | Result |
| :--- | :--- |
| **Dataset** | `insurance.csv` — **1,338** beneficiary records, **7** features |
| **Strongest Predictor** | `is_smoker` ($r = 0.787$, $\chi^2 = 848.22$, $p \approx 0.0$) |
| **Model** | `LinearRegression` (80/20 split, `random_state=42`) |
| **Test $R^2$ Score** | **`0.7988`** (~79.9% variance explained) |

---

## 🔄 ML Pipeline

```mermaid
flowchart LR
    A["Raw Data<br/>(1,338 x 7)"] --> B["EDA & Cleaning<br/>Drop duplicates, encode sex/smoker"]
    B --> C["Feature Engineering<br/>BMI categories & StandardScaler"]
    C --> D["Feature Selection<br/>Pearson r & Chi-Square Test"]
    D --> E["Linear Regression<br/>R² = 0.7988"]
```

---

## 💡 Key Insights & Engineering Decisions

- **Smoking Dominates Medical Risk:** Smokers show a **$r = 0.787$** correlation with medical charges, making `is_smoker` the single most influential predictor in the dataset.
- **Statistical Feature Validation:** Instead of blindly feeding all features into the model, categorical predictors were validated using **Chi-Square ($\chi^2$) tests of independence** (`scipy.stats.chi2_contingency`) alongside Pearson correlation (`age`: $r = 0.298$, `bmi_category_Obese`: $r = 0.200$).
- **Domain Feature Engineering:** Continuous `bmi` values were binned into clinical weight classes (`Underweight`, `Normal`, `Overweight`, `Obese`) using `pd.cut`, and numerical features (`age`, `bmi`, `children`) were standardized with `StandardScaler`.

---

<details>
<summary><b>📋 Dataset Schema (Click to expand)</b></summary>

| Feature | Type | Description |
| :--- | :--- | :--- |
| `age` | `int` | Age of the primary beneficiary |
| `sex` | `category` | Gender (`male`, `female`) → mapped to `is_female` |
| `bmi` | `float` | Body Mass Index ($\text{kg/m}^2$) |
| `children` | `int` | Number of dependents covered |
| `smoker` | `category` | Smoking status (`yes`, `no`) → mapped to `is_smoker` |
| `region` | `category` | US residential region (`northeast`, `northwest`, `southeast`, `southwest`) |
| `charges` | `float` | Individual medical costs billed by health insurance *(Target)* |

</details>

---

## 📁 Project Structure

```text
insurance-cost-prediction/
├── Project1-INSURANCE.ipynb   # Full EDA, statistical tests, and regression notebook
├── requirements.txt           # Python dependencies
├── .gitignore                 # Ignore checkpoints and virtual environments
└── README.md                  # Project documentation
```

---

## 🚀 Getting Started

```bash
git clone https://github.com/SwagatJena08/insurance-cost-prediction.git
cd insurance-cost-prediction
pip install -r requirements.txt
jupyter notebook Project1-INSURANCE.ipynb
```

> **Note:** Place `insurance.csv` in the repository root before running the notebook.

---

## 🔗 More ML Projects by Swagat

- [❤️ Heart Disease EDA & Feature Engineering](https://github.com/SwagatJena08/heart-disease-eda-feature-engineering)
- [🚗 Ford Used Car Price Prediction](https://github.com/SwagatJena08/ford-car-price-prediction)

---

<div align="center">

**Swagat Kumar Jena**  
📧 [jena.swagatkumar2004@gmail.com](mailto:jena.swagatkumar2004@gmail.com) · 🐙 [GitHub](https://github.com/SwagatJena08)

</div>
