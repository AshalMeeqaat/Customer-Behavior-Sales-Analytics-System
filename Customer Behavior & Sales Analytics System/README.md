# Imtiaz Mall Electronics — Customer Behavior Analysis

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Scikit-learn](https://img.shields.io/badge/scikit--learn-ML-green)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

A data science project for **DL 2001 – Introduction to Data Science** (BSDS-3).  
We were given a real-world scenario: Imtiaz Mall's electronics section is seeing declining sales and low customer retention. Our job was to dig into the data and figure out why — and what can be done about it.

---

## Problem Statement

Imtiaz Mall's electronics section is losing customers and not retaining them. As a data science team, we were asked to:
- Understand customer purchase patterns and behavior
- Predict average spending and likelihood of repeat purchases
- Segment customers into meaningful groups for targeted strategies

---

## What We Did

| Module | Task |
|--------|------|
| Module 1 | Data acquisition, cleaning, and feature engineering |
| Module 2 | Exploratory Data Analysis (univariate, bivariate, temporal) |
| Module 3A | Linear Regression — predict average spending per purchase |
| Module 3B | Decision Tree — classify whether a customer will purchase next month |
| Module 4 | K-Means Clustering — segment customers by purchase behavior |
| Module 5 | Comparison and actionable recommendations |

---

## Technologies Used

- Python 3.8+
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn (LinearRegression, DecisionTreeClassifier, KMeans, PCA, StandardScaler)
- Jupyter Notebook

---

## Folder Structure

```
imtiaz-electronics-analysis/
│
├── data/
│   └── electronics.json          # Dataset (download separately — see below)
│
├── notebooks/
│   └── ids_project_final.ipynb   # Main project notebook
│
├── src/
│   └── (helper scripts if any)
│
├── reports/
│   └── DL_2001-IDS_Project.pdf   # Original project statement
│
├── screenshots/
│   └── (add output screenshots here)
│
├── results/
│   └── (saved plots/model outputs)
│
├── README.md
├── requirements.txt
├── .gitignore
├── LICENSE
├── AUTHORS.md
└── run_project.md
```

---

## Dataset

**File:** `electronics.json`  
**Source:** Provided on the university portal (not included in this repo due to size).

**Key columns:**
- `Customer_ID`, `Age`, `Gender`, `Income_Level`
- `Transaction_ID`, `Purchase_Date`, `Product_Category`, `Brand`
- `Purchase_Amount`, `Average_Spending_Per_Purchase`
- `Purchase_Frequency_Per_Month`, `Brand_Affinity_Score`
- `Will_Purchase_Next_Month` (target for classification)

> Place `electronics.json` in the `data/` folder before running the notebook.  
> Update the dataset path in Cell 0 from `"electronics.json"` to `"../data/electronics.json"`.

---

## Installation

```bash
git clone https://github.com/your-username/imtiaz-electronics-analysis.git
cd imtiaz-electronics-analysis

pip install -r requirements.txt
```

---

## How to Run

See [run_project.md](run_project.md) for step-by-step instructions.

Quick start:

```bash
cd notebooks
jupyter notebook ids_project_final.ipynb
```

Run cells top to bottom. All outputs (plots, metrics) will appear inline.

---

## Models Used

### Linear Regression
- **Goal:** Predict average spending per purchase
- **Features:** Age, Purchase Amount, Purchase Frequency Per Month
- **Metrics:** MAE, MSE, R²
- **Output:** Predicted vs Actual scatter plot

### Decision Tree Classifier
- **Goal:** Predict if a customer will buy next month (binary: 0/1)
- **Features:** Purchase Frequency, Average Spending, Income Level
- **Criteria:** Gini Impurity, max_depth=5
- **Metrics:** Accuracy, Precision, Recall, F1 Score
- **Output:** Decision tree visualization, confusion matrix

### K-Means Clustering
- **Goal:** Segment customers into behavior-based groups
- **Optimal k:** Determined using Elbow Method (k=3)
- **Features:** Age, Purchase Amount, Avg Spending, Frequency, Brand Affinity
- **Output:** 2D PCA cluster plot, box plots per cluster

---

## Results Summary

- **Linear Regression:** The model captures general spending trends though with moderate R² — expected given limited feature set.
- **Decision Tree:** Achieves reasonable accuracy for next-month purchase prediction; income level and spending history are most informative features.
- **K-Means (k=3):** Three distinct customer segments identified — low-frequency budget buyers, mid-range regulars, and high-spend occasional buyers.

---

## Key Findings & Recommendations

1. **High-income customers** don't necessarily spend more per transaction — targeted promotions could increase cart value.
2. **Seasonal spikes** are visible in the temporal analysis — stock and campaign planning should align with peak months.
3. **Cluster 2 (high-spend, low-frequency)** customers are high-value but at-risk of churn — loyalty programs could help retain them.
4. The electronics sub-segment shows distinct behavior from the overall dataset — separate modeling for electronics may improve results.

---

## Screenshots

> Screenshots of key outputs (plots, metrics, tree visualizations) can be added to the `screenshots/` folder.

---

## Future Improvements

- Add more features (customer tenure, recency) for better model performance
- Try ensemble methods (Random Forest, XGBoost) for classification
- Use DBSCAN or hierarchical clustering as alternatives to K-Means
- Build a simple dashboard (Streamlit/Dash) for interactive exploration

---

## Contributors

See [AUTHORS.md](AUTHORS.md)

---

## License

MIT — see [LICENSE](LICENSE)
