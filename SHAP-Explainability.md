<html>
<body>
<!--StartFragment--><html><head></head><body><h1>SHAP Explainability</h1>
<p>SHAP (SHapley Additive exPlanations) is used to explain the XGBoost model's predictions — both globally (which features matter most across all customers) and locally (why the model gave a specific score to a specific customer).</p>
<hr>
<h2>Why SHAP?</h2>
<p>Tree-based models like XGBoost are often called "black boxes" because it's not obvious why they make a particular prediction. SHAP solves this by assigning each feature a contribution value for each prediction, rooted in cooperative game theory (Shapley values).</p>
<p><strong>Key properties:</strong></p>
<ul>
<li><strong>Consistency:</strong> if a feature's impact increases in the model, its SHAP value will never decrease</li>
<li><strong>Local accuracy:</strong> SHAP values for a prediction sum to the model's output (minus the baseline)</li>
<li><strong>Additivity:</strong> global importance = average of absolute local SHAP values across all samples</li>
</ul>
<p>This makes SHAP values more reliable and theoretically grounded than alternatives like built-in feature importances (which can be misleading for correlated features).</p>
<hr>
<h2>Implementation</h2>
<pre><code class="language-python">import shap

explainer   = shap.TreeExplainer(xgb)
shap_values = explainer.shap_values(X_test)
</code></pre>
<p><code>TreeExplainer</code> is used rather than <code>KernelExplainer</code> because it is exact (not approximate) for tree ensembles and runs in milliseconds.</p>
<hr>
<h2>Global Feature Importance</h2>
<p>Mean absolute SHAP values across the 1,409 test samples, ranked highest to lowest:</p>

Rank | Feature | SHAP Importance
-- | -- | --
1 | Tenure | 0.516
2 | Contract: Two Year | 0.514
3 | Internet: Fiber Optic | 0.346
4 | Contract: One Year | 0.233
5 | Payment: Electronic Check | 0.227
6 | Monthly Charges | 0.206
7 | Total Charges | 0.191
8 | Internet: No Service | 0.141
9 | Paperless Billing | 0.131
10 | Online Security | 0.113


<p><strong>Saved to:</strong> <code>feature_importance_shap.csv</code></p>
<hr>
<h2>Key Findings</h2>
<h3>1 — Tenure is the single strongest predictor</h3>
<p>A SHAP importance of 0.516 means that knowing how long a customer has been with the company moves the model's prediction by an average of 0.516 probability units. Short-tenure customers have large positive SHAP values (pushing the churn probability up); long-tenure customers have large negative SHAP values (pushing it down).</p>
<p>This aligns with the EDA finding that churned customers average 18.0 months vs 37.6 months for retained customers.</p>
<h3>2 — Contract type is nearly as powerful as tenure</h3>
<p>The two-year contract feature (SHAP = 0.514) is almost tied with tenure. Customers on two-year contracts receive a strong negative contribution to their churn score. This feature effectively encodes a commitment signal — customers who chose a long-term contract are self-selected for loyalty.</p>
<p>One-year contracts (SHAP = 0.233) also provide a protective effect, but much less so.</p>
<h3>3 — Fiber optic is a risk amplifier</h3>
<p>Internet service type (fiber optic indicator, SHAP = 0.346) increases predicted churn probability significantly. This is counter-intuitive at first glance — faster internet should be better. However, fiber optic customers also pay more, may have higher expectations, and may face more competition from rival fiber providers. Combined with other risk factors, fiber is a strong churn signal.</p>
<h3>4 — Electronic check is a payment risk flag</h3>
<p>Customers paying by electronic check receive an average SHAP uplift of 0.227 toward churn. This payment method has the highest churn rate (45.3%) in the raw data. The SHAP analysis confirms this is a genuine predictive signal even after controlling for other variables — it is not simply a proxy for monthly charges.</p>
<h3>5 — Online Security is protective</h3>
<p>The presence of an online security add-on (SHAP = 0.113, negative direction) reduces churn probability. Customers who have bundled services have more reasons to stay and incur switching costs if they leave.</p>
<hr>
<h2>Visualisations</h2>
<h3>SHAP Bar Chart (<code>shap_bar.png</code>)</h3>
<p>Horizontal bar chart of mean absolute SHAP values for all 30 features, sorted descending. Shows global importance at a glance.</p>
<pre><code class="language-python">shap.summary_plot(shap_values, X_test, plot_type='bar')
</code></pre>
<h3>SHAP Beeswarm / Dot Plot (<code>shap_dot.png</code>)</h3>
<p>Each point represents one customer. Position on the x-axis shows the SHAP value (positive = increases churn prediction, negative = decreases it). Colour encodes the feature value (red = high, blue = low).</p>
<pre><code class="language-python">shap.summary_plot(shap_values, X_test)
</code></pre>
<p>This plot reveals <strong>directionality</strong>:</p>
<ul>
<li>High tenure (red) → negative SHAP → lower churn probability</li>
<li>Two-year contract (red) → negative SHAP → lower churn probability</li>
<li>Fiber optic (red/1) → positive SHAP → higher churn probability</li>
<li>Electronic check (red/1) → positive SHAP → higher churn probability</li>
</ul>
<hr>
<h2>Exporting SHAP Values</h2>
<pre><code class="language-python">feat_imp_df = pd.DataFrame({
    'feature'         : X_test.columns,
    'shap_importance' : np.abs(shap_values).mean(axis=0)
}).sort_values('shap_importance', ascending=False)

feat_imp_df.to_csv('feature_importance_shap.csv', index=False)
</code></pre></body></html><!--EndFragment-->
</body>
</html>