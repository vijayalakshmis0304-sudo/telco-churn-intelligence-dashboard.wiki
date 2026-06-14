<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Exploratory Data Analysis</h1>
<p>EDA is performed in <code>telco_churn_analysis.ipynb</code> using the raw (unencoded) dataset so that results remain human-readable. Charts are saved as PNG files for use in reporting.</p>
<hr>
<h2>EDA Overview Chart (<code>eda_overview.png</code>)</h2>
<p>A 2×2 panel figure covering the four most important EDA questions:</p>
<p><strong>Panel 1 — Churn Distribution (bar chart)</strong>
5,174 retained vs 1,869 churned. Overall churn rate: 26.5%.</p>
<p><strong>Panel 2 — Monthly Charges vs Churn (boxplot)</strong>
Churned customers have a noticeably higher median monthly charge. The distribution for churned customers is left-skewed, indicating that even lower-cost churners pay more than the average retained customer.</p>
<p><strong>Panel 3 — Churn Rate by Contract Type (bar chart)</strong></p>

Contract | Churn Rate
-- | --
Month-to-month | 42.7%
One year | 11.3%
Two year | 2.8%


<p>A clear monotonic decrease — the longer a customer stays, the less likely they are to leave.</p></body></html><!--EndFragment-->
</body>
</html>