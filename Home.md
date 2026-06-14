Welcome to the telco-churn-intelligence-dashboard wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>📡 Telco Churn Intelligence — Project Wiki</h1>
<p>Welcome to the full project wiki for <strong>Telco Customer Churn Intelligence</strong>, an end-to-end machine learning pipeline built on the IBM Watson Telco dataset.</p>
<p>Use the sidebar (or the links below) to navigate between wiki pages.</p>
<hr>
<h2>📚 Wiki Pages</h2>

Page | Description
-- | --
Project Overview | What the project does, why it was built, and the business context
Dataset | Source data, schema, feature descriptions, and known data issues
Data Preprocessing | Cleaning steps, encoding strategy, feature engineering, and train/test split
Exploratory Data Analysis | Key EDA findings, hypothesis tests, and statistical results
ML Models | All three models, training approach, hyperparameters, and evaluation metrics
SHAP Explainability | How SHAP works, global and local feature importance, key findings
Risk Segmentation | How customers are scored, tiered, and prioritised for retention
Business Recommendations | Actionable strategies derived from the model output
Dashboard | What the HTML dashboard contains and how to use it
Power BI Integration | DAX measures and how to connect predictions to Power BI
How to Run | Step-by-step for Colab, local setup, and viewing the dashboard
Project Structure | Full file tree with descriptions
Results Summary | All key numbers in one place


<hr>
<h2>🛠 Stack at a Glance</h2>
<p><code>Python</code> · <code>pandas</code> · <code>scikit-learn</code> · <code>XGBoost</code> · <code>SHAP</code> · <code>SciPy</code> · <code>Matplotlib</code> · <code>Seaborn</code> · <code>Chart.js</code> · <code>HTML/CSS/JS</code></p></body></html><!--EndFragment-->
</body>
</html># 📡 Telco Churn Intelligence — Project Wiki

Welcome to the full project wiki for **Telco Customer Churn Intelligence**, an end-to-end machine learning pipeline built on the IBM Watson Telco dataset.

Use the sidebar (or the links below) to navigate between wiki pages.

---

## 📚 Wiki Pages

| Page | Description |
|---|---|
| [[Project Overview](https://claude.ai/chat/Project-Overview)](Project-Overview) | What the project does, why it was built, and the business context |
| [[Dataset](https://claude.ai/chat/Dataset)](Dataset) | Source data, schema, feature descriptions, and known data issues |
| [[Data Preprocessing](https://claude.ai/chat/Data-Preprocessing)](Data-Preprocessing) | Cleaning steps, encoding strategy, feature engineering, and train/test split |
| [[Exploratory Data Analysis](https://claude.ai/chat/Exploratory-Data-Analysis)](Exploratory-Data-Analysis) | Key EDA findings, hypothesis tests, and statistical results |
| [[ML Models](https://claude.ai/chat/ML-Models)](ML-Models) | All three models, training approach, hyperparameters, and evaluation metrics |
| [[SHAP Explainability](https://claude.ai/chat/SHAP-Explainability)](SHAP-Explainability) | How SHAP works, global and local feature importance, key findings |
| [[Risk Segmentation](https://claude.ai/chat/Risk-Segmentation)](Risk-Segmentation) | How customers are scored, tiered, and prioritised for retention |
| [[Business Recommendations](https://claude.ai/chat/Business-Recommendations)](Business-Recommendations) | Actionable strategies derived from the model output |
| [[Dashboard](https://claude.ai/chat/Dashboard)](Dashboard) | What the HTML dashboard contains and how to use it |
| [[Power BI Integration](https://claude.ai/chat/Power-BI-Integration)](Power-BI-Integration) | DAX measures and how to connect predictions to Power BI |
| [[How to Run](https://claude.ai/chat/How-to-Run)](How-to-Run) | Step-by-step for Colab, local setup, and viewing the dashboard |
| [[Project Structure](https://claude.ai/chat/Project-Structure)](Project-Structure) | Full file tree with descriptions |
| [[Results Summary](https://claude.ai/chat/Results-Summary)](Results-Summary) | All key numbers in one place |

---

## ⚡ Quick Stats

| | |
|---|---|
| Dataset | IBM Watson Telco · 7,043 customers · 21 features |
| Best Model | XGBoost |
| AUC-ROC | **0.8452** |
| F1 Score | **0.6029** |
| Churn Rate | **26.5%** (1,869 churned) |
| Revenue at Risk | **$219,154 / year** |
| Potential Savings | **$65,746 / year** (30% retention) |

---

## 🛠 Stack at a Glance

`Python` · `pandas` · `scikit-learn` · `XGBoost` · `SHAP` · `SciPy` · `Matplotlib` · `Seaborn` · `Chart.js` · `HTML/CSS/JS`