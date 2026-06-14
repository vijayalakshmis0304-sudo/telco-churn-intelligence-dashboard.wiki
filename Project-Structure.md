<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Project Structure</h1>
<pre><code>telco-churn-prediction/
│
├── telco_churn_analysis.ipynb            # Main notebook — full ML pipeline
├── telco_churn_dashboard.html            # Interactive analytics dashboard
├── README.md                             # Project overview and quick-start
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Source dataset (IBM Watson)
│
├── outputs/
│   ├── churn_predictions.csv             # XGBoost predictions + risk tiers for test set
│   ├── model_comparison.csv              # AUC-ROC + F1 for all three models
│   └── feature_importance_shap.csv       # Mean absolute SHAP values, all 30 features
│
├── images/
│   ├── eda_overview.png                  # 4-panel EDA (distribution, charges, contract, tenure)
│   ├── correlation_heatmap.png           # Feature correlation matrix (encoded features)
│   ├── roc_curve.png                     # ROC curves — LR, RF, XGBoost overlaid
│   ├── shap_bar.png                      # SHAP global importance bar chart
│   ├── shap_dot.png                      # SHAP beeswarm dot plot (directionality)
│   └── confusion_matrix.png             # XGBoost confusion matrix on test set
│
└── requirements.txt                      # Python dependencies
</code></pre>
<hr>
<h2>File Descriptions</h2>
<h3><code>telco_churn_analysis.ipynb</code></h3>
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
<h3><code>telco_churn_dashboard.html</code></h3>
<p>A standalone HTML file with embedded CSS and JavaScript. Requires only a browser to open. Uses Chart.js (loaded from CDN) for interactive bar and donut charts. All data is hardcoded from the notebook output.</p>
<hr>
<h3><code>data/WA_Fn-UseC_-Telco-Customer-Churn.csv</code></h3>
<p>The raw source dataset. Must be present in the same directory as the notebook (or in <code>data/</code> with the path updated in cell 3). Not committed to the repo if large — download from <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">Kaggle</a>.</p>
<hr>
<h3><code>outputs/churn_predictions.csv</code></h3>
<p>One row per test-set customer (1,409 rows). Columns:</p>
<ul>
<li>All 30 encoded model features</li>
<li><code>churn_probability</code> — XGBoost predicted probability (0–1)</li>
<li><code>predicted_churn</code> — binary label at 0.5 threshold</li>
<li><code>actual_churn</code> — ground truth</li>
<li><code>risk_tier</code> — Low Risk / Medium Risk / High Risk</li>
</ul>
<hr>
<h3><code>outputs/model_comparison.csv</code></h3>
<p>Three rows — one per model:</p>
<pre><code>model,auc_roc,f1_score
XGBoost,0.8452,0.6029
Logistic Regression,0.8421,0.6040
Random Forest,0.8204,0.5482
</code></pre>
<hr>
<h3><code>outputs/feature_importance_shap.csv</code></h3>
<p>30 rows — one per feature — sorted by <code>shap_importance</code> descending:</p>
<pre><code>feature,shap_importance
tenure,0.516194
Contract_Two year,0.514144
InternetService_Fiber optic,0.345648
...
</code></pre>
<hr>
<h3><code>requirements.txt</code></h3>
<pre><code>pandas&gt;=1.5
numpy&gt;=1.23
matplotlib&gt;=3.6
seaborn&gt;=0.12
scikit-learn&gt;=1.2
xgboost&gt;=1.7
shap&gt;=0.41
scipy&gt;=1.9
jupyter&gt;=1.0
</code></pre></body></html><!--EndFragment-->
</body>
</html># Project Structure

```
telco-churn-prediction/
│
├── telco_churn_analysis.ipynb            # Main notebook — full ML pipeline
├── telco_churn_dashboard.html            # Interactive analytics dashboard
├── README.md                             # Project overview and quick-start
│
├── data/
│   └── WA_Fn-UseC_-Telco-Customer-Churn.csv   # Source dataset (IBM Watson)
│
├── outputs/
│   ├── churn_predictions.csv             # XGBoost predictions + risk tiers for test set
│   ├── model_comparison.csv              # AUC-ROC + F1 for all three models
│   └── feature_importance_shap.csv       # Mean absolute SHAP values, all 30 features
│
├── images/
│   ├── eda_overview.png                  # 4-panel EDA (distribution, charges, contract, tenure)
│   ├── correlation_heatmap.png           # Feature correlation matrix (encoded features)
│   ├── roc_curve.png                     # ROC curves — LR, RF, XGBoost overlaid
│   ├── shap_bar.png                      # SHAP global importance bar chart
│   ├── shap_dot.png                      # SHAP beeswarm dot plot (directionality)
│   └── confusion_matrix.png             # XGBoost confusion matrix on test set
│
└── requirements.txt                      # Python dependencies
```

---

## File Descriptions

### `telco_churn_analysis.ipynb`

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

### `telco_churn_dashboard.html`

A standalone HTML file with embedded CSS and JavaScript. Requires only a browser to open. Uses Chart.js (loaded from CDN) for interactive bar and donut charts. All data is hardcoded from the notebook output.

---

### `data/WA_Fn-UseC_-Telco-Customer-Churn.csv`

The raw source dataset. Must be present in the same directory as the notebook (or in `data/` with the path updated in cell 3). Not committed to the repo if large — download from [[Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn).

---

### `outputs/churn_predictions.csv`

One row per test-set customer (1,409 rows). Columns:

- All 30 encoded model features
- `churn_probability` — XGBoost predicted probability (0–1)
- `predicted_churn` — binary label at 0.5 threshold
- `actual_churn` — ground truth
- `risk_tier` — Low Risk / Medium Risk / High Risk

---

### `outputs/model_comparison.csv`

Three rows — one per model:

```
model,auc_roc,f1_score
XGBoost,0.8452,0.6029
Logistic Regression,0.8421,0.6040
Random Forest,0.8204,0.5482
```

---

### `outputs/feature_importance_shap.csv`

30 rows — one per feature — sorted by `shap_importance` descending:

```
feature,shap_importance
tenure,0.516194
Contract_Two year,0.514144
InternetService_Fiber optic,0.345648
...
```

---

### `requirements.txt`

```
pandas>=1.5
numpy>=1.23
matplotlib>=3.6
seaborn>=0.12
scikit-learn>=1.2
xgboost>=1.7
shap>=0.41
scipy>=1.9
jupyter>=1.0
```