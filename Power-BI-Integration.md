<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Power BI Integration</h1>
<p>The notebook exports three CSV files that can be loaded directly into Power BI Desktop to build a live, filterable version of the dashboard.</p>
<hr>
<h2>Files to Import</h2>

File | Content | Use in Power BI
-- | -- | --
WA_Fn-UseC_-Telco-Customer-Churn.csv | Raw customer data | Demographics, services, charges
churn_predictions.csv | XGBoost scores + risk tiers | Churn probability, risk segmentation
feature_importance_shap.csv | SHAP values per feature | Feature importance visuals
model_comparison.csv | Model metrics | Performance comparison table


<hr>
<h2>Conditional Formatting Tips</h2>
<ul>
<li>Colour <code>risk_tier</code> column: High Risk → red, Medium → amber, Low → green</li>
<li>Apply data bars to <code>churn_probability</code> column in the customer table</li>
<li>Use background colour rules on <code>Churn Rate %</code> card: &gt; 30% = red, 20–30% = amber, &lt; 20% = green</li>
</ul></body></html><!--EndFragment-->
</body>
</html>