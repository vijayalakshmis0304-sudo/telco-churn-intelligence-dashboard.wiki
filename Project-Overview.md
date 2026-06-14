# Project Overview

## The Problem

Customer churn is one of the most expensive problems in the telecommunications industry. Acquiring a new customer costs 5–7× more than retaining an existing one. Despite this, most telco companies only identify churners *after* they've already left — by which point it's too late.

This project answers a different question: **can we predict who is about to churn, before they do, and explain why?**

Using historical customer data from 7,043 accounts, the goal was to:

1. Understand which customer behaviours and attributes are most strongly linked to churn
2. Build a model that scores every customer by their probability of churning
3. Explain the model's decisions using SHAP so that business teams can trust and act on the output
4. Quantify the financial impact and generate concrete retention recommendations
5. Present everything through an interactive dashboard without requiring any BI software

---

## Business Context

The dataset represents a US-based telco. At the time of analysis:

- **26.5%** of customers had churned — significantly above the industry average of 1.5–2% monthly (or ~20% annualised)
- **Month-to-month** customers churn at 42.7% vs just 2.8% for two-year contract holders
- **Electronic check** payers churn at 45.3% — nearly 3× the rate of auto-pay customers
- **Fiber optic** internet customers churn at 41.9%, suggesting a product-market fit or service quality issue
- Customers in their **first 12 months** churn at 47.4% — the highest-risk period by far

These patterns point to clear, actionable levers: contract incentives, payment method migration, early-tenure onboarding, and service bundling.

---

## Scope

This is a **binary classification** project. The target variable is `Churn` (Yes / No), recast as `1` / `0`.

The pipeline covers:

- Data cleaning and preprocessing
- Exploratory data analysis (EDA)
- Statistical hypothesis testing
- Feature engineering and encoding
- Training and comparing three ML models (Logistic Regression, Random Forest, XGBoost)
- SHAP-based model explainability
- Customer risk scoring and tier segmentation
- Business impact quantification
- Export of predictions and artefacts
- Interactive HTML dashboard

---

## What This Project Is Not

- It does not deploy a live prediction API or web service
- It does not use real-time streaming data
- It does not cover deep learning or neural network approaches
- The dashboard is a static HTML file — not a backend-connected application

---

## Academic Context

Built as part of an **MSc Data Science** programme. The project demonstrates the full data science workflow from raw data to business insight, with a particular emphasis on explainability (XAI) and communicating results to non-technical stakeholders.