<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Risk Segmentation</h1>
<p>After training, the XGBoost model scores every customer in the test set with a churn probability between 0 and 1. These scores are bucketed into three risk tiers to make the output actionable for retention teams.</p>
<hr>
<h2>Risk Tier Definitions</h2>

Tier | Probability Range | Meaning
-- | -- | --
🟢 Low Risk | 0.0 – 0.30 | Customer is unlikely to churn; no intervention needed
🟡 Medium Risk | 0.30 – 0.60 | Elevated risk; monitor and consider light-touch retention
🔴 High Risk | 0.60 – 1.0 | Immediate action required; likely to churn without intervention


<p>The high-risk group (199 customers, ~14%) represents the priority intervention list. These are customers the model predicts have a &gt;60% probability of churning.</p>
<hr>
<h2>Revenue at Risk</h2>
<p>Based on the top 20% predicted churn probability (282 customers) and average monthly charge of $64.76:</p>
<pre><code>High-risk customers (top 20%)  : 282
Annual revenue at risk          : $219,154
If 30% retained via offers      : $65,746 saved per year
</code></pre>
<p>Even a conservative 30% success rate on retention interventions yields substantial savings relative to the cost of outreach.</p>
<hr>
<h2>Implementation</h2>
<pre><code class="language-python">output = X_test.copy()
output['churn_probability'] = xgb_prob
output['predicted_churn']   = xgb_pred
output['actual_churn']      = y_test.values
output['risk_tier'] = pd.cut(
    xgb_prob,
    bins=[0, 0.3, 0.6, 1.0],
    labels=['Low Risk', 'Medium Risk', 'High Risk']
)
output.to_csv('churn_predictions.csv', index=False)
</code></pre>
<p><strong>Output file:</strong> <code>churn_predictions.csv</code></p>
<p>Each row in this file represents a test-set customer with:</p>
<ul>
<li>All 30 model features</li>
<li><code>churn_probability</code> — the model's raw score (0–1)</li>
<li><code>predicted_churn</code> — binary prediction at the 0.5 threshold</li>
<li><code>actual_churn</code> — ground truth label</li>
<li><code>risk_tier</code> — the bucketed risk category</li>
</ul>
<hr>
<h2>How to Use the Predictions</h2>
<p><strong>For a retention team:</strong></p>
<ol>
<li>Filter <code>churn_predictions.csv</code> to <code>risk_tier == "High Risk"</code></li>
<li>Sort by <code>churn_probability</code> descending</li>
<li>Cross-reference with your CRM to get customer contact details</li>
<li>Prioritise outreach to customers with month-to-month contracts and fiber optic service</li>
</ol>
<p><strong>For Power BI / reporting:</strong>
Load <code>churn_predictions.csv</code> alongside the original dataset. Join on shared features to recover <code>customerID</code> if needed, then build dashboards around <code>risk_tier</code> and <code>churn_probability</code>.</p>
<hr>
<h2>Adjusting the Threshold</h2>
<p>The default classification threshold of <strong>0.5</strong> is not always optimal. Depending on business priorities:</p>
<ul>
<li><strong>Lower threshold (e.g. 0.4):</strong> Catches more churners (higher recall) but also flags more non-churners (lower precision). Better when the cost of missing a churner is high.</li>
<li><strong>Higher threshold (e.g. 0.65):</strong> More conservative — only flags customers the model is very confident about. Better when retention offer budgets are limited.</li>
</ul>
<p>The <code>churn_probability</code> column in the output file allows the threshold to be changed post-hoc without rerunning the model.</p></body></html><!--EndFragment-->
</body>
</html>