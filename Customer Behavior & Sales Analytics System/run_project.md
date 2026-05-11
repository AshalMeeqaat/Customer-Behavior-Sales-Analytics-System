# How to Run This Project

## Prerequisites

- Python 3.8 or higher
- `pip` package manager
- Jupyter Notebook or JupyterLab
- The `electronics.json` dataset (download from the course portal)

---

## Step 1 — Clone the Repository

```bash
git clone https://github.com/your-username/imtiaz-electronics-analysis.git
cd imtiaz-electronics-analysis
```

---

## Step 2 — Set Up the Environment

It's good practice to use a virtual environment:

```bash
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate
```

Then install dependencies:

```bash
pip install -r requirements.txt
```

---

## Step 3 — Add the Dataset

Place the `electronics.json` file inside the `data/` folder:

```
imtiaz-electronics-analysis/
└── data/
    └── electronics.json   ← put it here
```

**Important:** The notebook currently reads the file with:
```python
data = pd.read_json("electronics.json")
```

Update this line in **Cell 0** to:
```python
data = pd.read_json("../data/electronics.json")
```

This ensures the path works correctly when running from the `notebooks/` folder.

---

## Step 4 — Launch Jupyter

```bash
cd notebooks
jupyter notebook ids_project_final.ipynb
```

Or from the project root:

```bash
jupyter notebook notebooks/ids_project_final.ipynb
```

---

## Step 5 — Run the Notebook

Run cells **sequentially from top to bottom**. Each module builds on the data prepared in the previous one.

| Cells | Module |
|-------|--------|
| 0–6   | Data Acquisition & Preprocessing |
| 7–11  | Exploratory Data Analysis |
| 12    | K-Means Clustering |
| 13–15 | Regression & Decision Tree |

---

## Notes

- Cell 7 uses `df` — make sure `data_cleaned` is assigned to `df` or update the variable name.
- Cell 8 also uses `df` — same note above applies.
- Cell 12 has a minor typo: `df_scaled = scaler.fit_transform(df_numeric)t` — remove the trailing `t` if re-running from scratch.
- The notebook was developed and run on the original dataset; all outputs are preserved in the uploaded `.ipynb` file.

---

## Expected Outputs

- Histograms and boxplots for univariate analysis
- Scatterplots and correlation heatmap for bivariate analysis
- Line plots for temporal trends
- Elbow curve + PCA scatter for clustering
- Predicted vs Actual plot for linear regression
- Decision tree diagram + confusion matrix for classification
