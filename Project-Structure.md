<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Structure</h1>
<pre><code>telco-churn-intelligence-dashboard/
│
├── Code/
│   └── telco_churn_analysis.ipynb            # Main notebook — full ML pipeline
│
├── Dashboard-HTML/
│   └── telco_churn_dashboard.html            # Interactive analytics dashboard (open in browser)
│
├── Dashboard-Preview/
│   └── dashboard-preview.png                 # Screenshot used in README preview
│
├── Dataset/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv # Source dataset (IBM Watson · 7,043 rows)
│
├── .gitignore
├── LICENSE                                   # MIT License
├── requirements.txt                          # Python dependencies
└── README.md
</code></pre>
<hr>
<h2>File Descriptions</h2>
<h3><code>Code/telco_churn_analysis.ipynb</code></h3>
<p>The core of the project. A single Jupyter notebook covering the entire pipeline:</p>

Cell | Stage
-- | --
1 | Install xgboost and shap
2 | Import all libraries
3 | Load and inspect dataset
4 | Clean TotalCharges, drop customerID, encode target
5 | Encode categorical features (binary + one-hot)
6 | Train/test split + StandardScaler
7 | EDA — 4-panel chart + save PNG
8 | Correlation heatmap
9 | Hypothesis Test 1 — Monthly Charges vs Churn (t-test)
10 | Hypothesis Test 2 — Contract vs Churn (chi-squared)
11 | Hypothesis Test 3 — Tenure vs Churn (t-test)
12 | Logistic Regression — train, evaluate, print report
13 | Random Forest — train, evaluate
14 | XGBoost — train, evaluate, ROC curve
15 | SHAP — TreeExplainer, bar chart, dot plot
16 | Business Impact Report
17 | Export all CSVs and PNGs


<hr>
<h3><code>Dashboard-HTML/telco_churn_dashboard.html</code></h3>
<p>A standalone HTML file with embedded CSS and JavaScript. Requires only a browser to open. Uses Chart.js (loaded from CDN) for interactive bar and donut charts. All data is hardcoded from the notebook output.</p>
<hr>
<h3><code>Dashboard-Preview/dashboard-preview.png</code></h3>
<p>A screenshot of the dashboard used in the README as a visual preview. Helps visitors understand what the project looks like without clicking through to the HTML file.</p>
<hr>
<h3><code>Dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv</code></h3>
<p>The raw source dataset. Must be uploaded to the same directory as the notebook when running in Colab, or placed at the path referenced in cell 3 when running locally. Available on <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">Kaggle</a>.</p>
<hr>
<h3><code>requirements.txt</code></h3>
<pre><code>pandas&gt;=1.5.0
numpy&gt;=1.23.0
matplotlib&gt;=3.6.0
seaborn&gt;=0.12.0
scikit-learn&gt;=1.2.0
xgboost&gt;=1.7.0
shap&gt;=0.41.0
scipy&gt;=1.9.0
jupyter&gt;=1.0.0
ipykernel&gt;=6.0.0
</code></pre>
<p>Install with: <code>pip install -r requirements.txt</code></p></body></html><!--EndFragment-->
</body>
</html># Project Structure

```
telco-churn-intelligence-dashboard/
│
├── Code/
│   └── telco_churn_analysis.ipynb            # Main notebook — full ML pipeline
│
├── Dashboard-HTML/
│   └── telco_churn_dashboard.html            # Interactive analytics dashboard (open in browser)
│
├── Dashboard-Preview/
│   └── dashboard-preview.png                 # Screenshot used in README preview
│
├── Dataset/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv # Source dataset (IBM Watson · 7,043 rows)
│
├── .gitignore
├── LICENSE                                   # MIT License
├── requirements.txt                          # Python dependencies
└── README.md
```

---

## File Descriptions

### `Code/telco_churn_analysis.ipynb`

The core of the project. A single Jupyter notebook covering the entire pipeline:

| Cell | Stage |
|---|---|
| 1 | Install xgboost and shap |
| 2 | Import all libraries |
| 3 | Load and inspect dataset |
| 4 | Clean TotalCharges, drop customerID, encode target |
| 5 | Encode categorical features (binary + one-hot) |
| 6 | Train/test split + StandardScaler |
| 7 | EDA — 4-panel chart + save PNG |
| 8 | Correlation heatmap |
| 9 | Hypothesis Test 1 — Monthly Charges vs Churn (t-test) |
| 10 | Hypothesis Test 2 — Contract vs Churn (chi-squared) |
| 11 | Hypothesis Test 3 — Tenure vs Churn (t-test) |
| 12 | Logistic Regression — train, evaluate, print report |
| 13 | Random Forest — train, evaluate |
| 14 | XGBoost — train, evaluate, ROC curve |
| 15 | SHAP — TreeExplainer, bar chart, dot plot |
| 16 | Business Impact Report |
| 17 | Export all CSVs and PNGs |

---

### `Dashboard-HTML/telco_churn_dashboard.html`

A standalone HTML file with embedded CSS and JavaScript. Requires only a browser to open. Uses Chart.js (loaded from CDN) for interactive bar and donut charts. All data is hardcoded from the notebook output.

---

### `Dashboard-Preview/dashboard-preview.png`

A screenshot of the dashboard used in the README as a visual preview. Helps visitors understand what the project looks like without clicking through to the HTML file.

---

### `Dataset/WA_Fn-UseC_-Telco-Customer-Churn.csv`

The raw source dataset. Must be uploaded to the same directory as the notebook when running in Colab, or placed at the path referenced in cell 3 when running locally. Available on [[Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

---

### `requirements.txt`

```
pandas>=1.5.0
numpy>=1.23.0
matplotlib>=3.6.0
seaborn>=0.12.0
scikit-learn>=1.2.0
xgboost>=1.7.0
shap>=0.41.0
scipy>=1.9.0
jupyter>=1.0.0
ipykernel>=6.0.0
```

Install with: `pip install -r requirements.txt`