# Medical Insurance Cost Prediction

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-Regression-orange.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626.svg)

End-to-end exploratory data analysis, statistical feature selection, and Linear Regression modeling to predict individual medical insurance charges based on demographic and lifestyle factors.

## Overview

This project analyzes health insurance billing data (`insurance.csv`, 1,338 records) to uncover the strongest drivers of medical costs and build a predictive regression model.

## Dataset Features

| Feature | Description |
| :--- | :--- |
| `age` | Age of primary beneficiary |
| `sex` | Gender (`male`, `female`) |
| `bmi` | Body Mass Index ($\text{kg/m}^2$) |
| `children` | Number of dependents covered by insurance |
| `smoker` | Smoking status (`yes`, `no`) |
| `region` | Residential area in the US (`northeast`, `northwest`, `southeast`, `southwest`) |
| `charges` | Individual medical costs billed by health insurance *(target)* |

## Methodology

1. **Exploratory Data Analysis (EDA):** Inspected distributions, summary statistics, missing values, boxen plots for outliers, and correlation heatmaps.
2. **Data Cleaning & Preprocessing:** Removed duplicate rows, encoded binary variables (`is_female`, `is_smoker`), and applied one-hot encoding (`drop_first=True`) to `region`.
3. **Feature Engineering & Selection:**
   - Created `bmi_category` bins (`Underweight`, `Normal`, `Overweight`, `Obese`).
   - Standardized numerical features (`age`, `bmi`, `children`) using `StandardScaler`.
   - Performed **Chi-Square ($\chi^2$) tests of independence** (`scipy.stats.chi2_contingency`) alongside Pearson correlation to retain statistically significant predictors.
4. **Modeling & Evaluation:** Trained a `LinearRegression` model with an 80/20 train-test split (`random_state=42`).

## Results

- **Key Cost Driver:** Smoking status (`is_smoker`) showed the strongest positive correlation with medical charges ($r = 0.787$), followed by `age` ($r = 0.298$) and `bmi_category_Obese` ($r = 0.200$).
- **Model Performance:** Achieved an **$R^2$ Score of `0.7988`** (~79.9% variance explained) on the held-out test set.

## Tech Stack

- **Language:** Python
- **Data & Stats:** NumPy, Pandas, SciPy
- **Visualization:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn

## Getting Started

```bash
pip install -r requirements.txt
jupyter notebook Project1-INSURANCE.ipynb
```

> **Note:** Place `insurance.csv` in the project root directory before running the notebook.

## Author

**Swagat Kumar Jena**  
Email: [jena.swagatkumar2004@gmail.com](mailto:jena.swagatkumar2004@gmail.com)
