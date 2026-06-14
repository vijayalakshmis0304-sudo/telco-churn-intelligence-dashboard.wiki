<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Business Recommendations</h1>
<p>These recommendations are derived directly from the ML model output and SHAP analysis — not generic industry advice. Each one maps to a specific finding from the data.</p>
<hr>
<h2>Priority 1 — Immediate Outreach to High-Risk Customers 🚨</h2>
<p><strong>Trigger:</strong> <code>churn_probability &gt; 0.60</code> (199 customers in test set; scales to ~$219K annual revenue at risk)</p>
<p><strong>Action:</strong> Deploy a targeted retention campaign to the high-risk tier <em>before</em> they churn. Personalise by risk profile:</p>
<ul>
<li>Month-to-month + fiber optic → price sensitivity is high; offer a contract upgrade bundle</li>
<li>Electronic check payers in high risk → billing friction; offer payment method switch incentive</li>
<li>Tenure &lt; 12 months + high risk → onboarding failure; escalate to customer success team</li>
</ul>
<p><strong>Why it works:</strong> Retention is dramatically cheaper than acquisition. Even a 30% conversion rate on the high-risk list saves an estimated $65,746 per year.</p>
<hr>
<h2>Priority 2 — Contract Upgrade Campaign 📋</h2>
<p><strong>Finding:</strong> Month-to-month churn = 42.7% · One year = 11.3% · Two year = 2.8%
<strong>SHAP:</strong> Contract type is the second-most impactful feature (importance 0.514), nearly equal to tenure</p>
<p><strong>Action:</strong> Incentivise month-to-month customers to switch to annual or two-year plans. Suggested levers:</p>
<ul>
<li>Offer 1–2 months free on upgrade to annual contract</li>
<li>Bundle streaming services or online security at a discounted rate for two-year sign-ups</li>
<li>Time the offer at the customer's 11-month mark (before renewal risk peaks)</li>
</ul>
<p><strong>Impact estimate:</strong> Month-to-month is 55% of the customer base. Even 10% conversion to one-year contracts could reduce the overall churn rate by 3–4 percentage points, saving ~$165K in lifetime value.</p>
<hr>
<h2>Priority 3 — Payment Method Migration 💳</h2>
<p><strong>Finding:</strong> Electronic check churn = 45.3% vs auto-pay methods ~16%
<strong>SHAP:</strong> Electronic check is the 5th most important feature (importance 0.227)</p>
<p><strong>Action:</strong> Actively migrate electronic check customers to automatic payment methods.</p>
<ul>
<li>Offer a 5% monthly bill credit for switching to bank transfer or credit card auto-pay</li>
<li>Include a payment method prompt at the 6-month service review touchpoint</li>
<li>Make auto-pay the default option in the sign-up flow for new customers</li>
</ul>
<p><strong>Why it works:</strong> Auto-pay customers churn at roughly one-third the rate of manual payers. The causal mechanism isn't just convenience — auto-pay reduces monthly friction and disengagement, two early churn signals.</p>
<hr>
<h2>Priority 4 — Fiber Optic Service Bundle 🛡️</h2>
<p><strong>Finding:</strong> Fiber optic churn = 41.9% · No internet = 7.4%
<strong>SHAP:</strong> Online Security (importance 0.113) and Tech Support both have protective negative SHAP values — having them reduces predicted churn</p>
<p><strong>Action:</strong> Introduce a discounted "Peace of Mind Bundle" for fiber customers:</p>
<ul>
<li>OnlineSecurity + TechSupport at a reduced combined price</li>
<li>DeviceProtection add-on as a free trial for the first 3 months</li>
<li>Frame as a premium fiber experience, not just upselling</li>
</ul>
<p><strong>Why it works:</strong> Fiber customers are already paying a premium. Their high churn rate suggests unmet expectations — likely around reliability and support. Bundling support services increases switching costs and perceived value.</p>
<hr>
<h2>Priority 5 — Early-Tenure Loyalty Programme 📅</h2>
<p><strong>Finding:</strong> 0–12 month churn = 47.4% · Churned avg tenure = 18 months
<strong>SHAP:</strong> Tenure is the single strongest feature (importance 0.516)</p>
<p><strong>Action:</strong> Implement a structured onboarding and loyalty programme for new customers:</p>

Milestone | Touchpoint
-- | --
Month 1 | Welcome call + service walkthrough
Month 3 | Usage check-in + feature adoption nudge
Month 6 | Mid-year satisfaction survey + loyalty reward
Month 11 | Renewal offer — contract upgrade incentive
Month 12 | Loyalty discount if staying for a second year


<hr>
<h2>A Note on Causality</h2>
<p>These recommendations are based on <strong>correlation</strong> in historical data, not proven causation. For example, the fact that two-year contract customers churn less may partly reflect that loyal customers <em>choose</em> longer contracts — not that longer contracts <em>make</em> customers loyal.</p>
<p>Where possible, A/B test interventions before full rollout to measure true causal lift.</p></body></html><!--EndFragment-->
</body>
</html>