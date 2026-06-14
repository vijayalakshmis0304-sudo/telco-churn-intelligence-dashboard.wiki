<html>
<body>
<!--StartFragment--><html><head></head><body><h1>ML Models</h1>
<p>Three classifiers are trained and compared. All use the same 80/20 stratified split and the same 30-feature preprocessed input.</p>
<hr>
<h2>Models Compared</h2>

# | Model | AUC-ROC | F1 Score | Status
-- | -- | -- | -- | --
1 | XGBoost | 0.8452 | 0.6029 | ✅ Best
2 | Logistic Regression | 0.8421 | 0.6040 | Runner-up
3 | Random Forest | 0.8204 | 0.5482 | Baseline


<p>XGBoost was selected as the final model based on AUC-ROC. Logistic Regression is extremely close and would be a strong choice in production where interpretability is prioritised over marginal performance gains.</p>
<hr>
<h2>Model 1 — Logistic Regression</h2>
<p>A linear baseline — fast, interpretable, and surprisingly competitive.</p>
<pre><code class="language-python">lr = LogisticRegression(random_state=42, max_iter=1000)
lr.fit(X_train, y_train)
</code></pre>
<p><strong>Configuration:</strong></p>
<ul>
<li>Solver: <code>lbfgs</code> (default)</li>
<li>Max iterations: 1000 (increased from default 100 to ensure convergence)</li>
<li>Regularisation: L2 (default, <code>C=1.0</code>)</li>
<li><code>random_state=42</code></li>
</ul>
<p><strong>Results:</strong></p>
<ul>
<li>AUC-ROC: <strong>0.8421</strong></li>
<li>F1 Score: <strong>0.6040</strong></li>
</ul>
<p>The fact that logistic regression performs near-identically to XGBoost on AUC-ROC suggests that the underlying relationships between features and churn are largely linear or at least well-captured by a linear decision boundary. The key non-linearity is around tenure and contract type combinations.</p>
<hr>
<h2>Model 2 — Random Forest</h2>
<p>An ensemble of decision trees; serves as a non-linear baseline.</p>
<pre><code class="language-python">rf = RandomForestClassifier(random_state=42)
rf.fit(X_train, y_train)
</code></pre>
<p><strong>Configuration:</strong></p>
<ul>
<li>Default scikit-learn parameters (100 estimators, no max depth)</li>
<li><code>random_state=42</code></li>
</ul>
<p><strong>Results:</strong></p>
<ul>
<li>AUC-ROC: <strong>0.8204</strong></li>
<li>F1 Score: <strong>0.5482</strong></li>
</ul>
<p>Random Forest underperforms both other models. Default hyperparameters likely lead to overfitting on the training set; tuning <code>max_depth</code>, <code>min_samples_leaf</code>, or <code>n_estimators</code> would likely improve this. Not pursued further since XGBoost already outperforms with defaults.</p>
<hr>
<h2>Model 3 — XGBoost (Selected)</h2>
<p>Gradient boosted trees — the best-performing model.</p>
<pre><code class="language-python">from xgboost import XGBClassifier

xgb = XGBClassifier(
    use_label_encoder=False,
    eval_metric='logloss',
    random_state=42
)
xgb.fit(X_train, y_train)
</code></pre>
<p><strong>Configuration:</strong></p>
<ul>
<li>Default XGBoost parameters (100 estimators, max_depth=6, learning_rate=0.3)</li>
<li><code>eval_metric='logloss'</code> to suppress deprecation warning</li>
<li><code>random_state=42</code></li>
</ul>
<p><strong>Results:</strong></p>
<ul>
<li>AUC-ROC: <strong>0.8452</strong></li>
<li>F1 Score: <strong>0.6029</strong></li>
</ul>
<p><strong>Why XGBoost wins:</strong>
XGBoost's sequential boosting strategy corrects residual errors from prior trees, making it better at capturing interaction effects (e.g. a month-to-month customer with fiber optic and electronic check payment — a triple-risk combination). Random Forest builds trees in parallel without this correction step.</p>
<hr>
<h2>Evaluation Metrics</h2>
<h3>Why AUC-ROC?</h3>
<p>AUC-ROC measures the model's ability to <strong>rank</strong> churners above non-churners across all possible decision thresholds. This matters more than accuracy because:</p>
<ul>
<li>Accuracy on this dataset would be ~73.5% for a model that predicts "no churn" for everyone — which is useless</li>
<li>AUC-ROC of 0.845 means the model correctly ranks a random churner above a random non-churner 84.5% of the time</li>
<li>It is threshold-independent, which is important when the business may want to adjust sensitivity (catch more churners at the cost of more false positives)</li>
</ul>
<h3>Why F1 Score?</h3>
<p>F1 balances precision and recall for the <strong>positive (churn) class</strong>. In a churn context:</p>
<ul>
<li><strong>False negatives</strong> (missed churners) are costly — we fail to intervene</li>
<li><strong>False positives</strong> (wrongly flagged non-churners) are less costly — we send a retention offer to someone who wasn't going to leave anyway</li>
</ul>
<p>F1 provides a single metric that accounts for both, and is more meaningful than accuracy for imbalanced classes.</p>
<h3>ROC Curve (<code>roc_curve.png</code>)</h3>
<p>All three models' ROC curves are plotted together for visual comparison. XGBoost's curve is consistently above the others, with the largest area under the curve.</p>
<h3>Confusion Matrix (<code>confusion_matrix.png</code>)</h3>
<p>Generated for the XGBoost model at the default 0.5 classification threshold.</p>
<hr>
<h2>Model Comparison Output</h2>
<p>Results are saved to <code>model_comparison.csv</code>:</p>
<pre><code>model,auc_roc,f1_score
XGBoost,0.8452,0.6029
Logistic Regression,0.8421,0.6040
Random Forest,0.8204,0.5482
</code></pre>
<hr>
<h2>Potential Improvements</h2>
<ul>
<li><strong>Hyperparameter tuning:</strong> <code>GridSearchCV</code> or <code>Optuna</code> on XGBoost (<code>max_depth</code>, <code>learning_rate</code>, <code>n_estimators</code>, <code>scale_pos_weight</code>)</li>
<li><strong>Class imbalance handling:</strong> <code>scale_pos_weight</code> in XGBoost or SMOTE oversampling</li>
<li><strong>Threshold optimisation:</strong> Adjust classification threshold (e.g. 0.4) to increase recall at the cost of precision — appropriate if missing a churner is more costly than a false alarm</li>
<li><strong>Feature selection:</strong> Remove low-SHAP features to simplify the model</li>
<li><strong>Stacking:</strong> Combine XGBoost and Logistic Regression predictions</li>
</ul></body></html><!--EndFragment-->
</body>
</html>