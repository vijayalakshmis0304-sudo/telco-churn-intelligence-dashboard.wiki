<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Dataset</h1>
<h2>Source</h2>
<p><strong>IBM Watson Analytics Sample Data — Telco Customer Churn</strong>
<code>WA_Fn-UseC_-Telco-Customer-Churn.csv</code></p>
<p>Originally published by IBM as a sample dataset for Watson Analytics. Publicly available on <a href="https://www.kaggle.com/datasets/blastchar/telco-customer-churn">Kaggle</a> and the IBM community.</p>
<ul>
<li><strong>Rows:</strong> 7,043 customers</li>
<li><strong>Columns:</strong> 21 features (including the target)</li>
<li><strong>Target:</strong> <code>Churn</code> — whether the customer left within the last month (<code>Yes</code> / <code>No</code>)</li>
</ul>
<hr>
<h2>Feature Schema</h2>
<h3>Customer Demographics</h3>

Column | Type | Description
-- | -- | --
customerID | string | Unique customer identifier — dropped before modelling
gender | binary | Male / Female
SeniorCitizen | binary int | 1 = senior citizen (65+), 0 = not
Partner | binary | Whether the customer has a partner (Yes / No)
Dependents | binary | Whether the customer has dependents (Yes / No)

</body></html><!--EndFragment-->
</body>
</html># Dataset

## Source

**IBM Watson Analytics Sample Data — Telco Customer Churn**
`WA_Fn-UseC_-Telco-Customer-Churn.csv`

Originally published by IBM as a sample dataset for Watson Analytics. Publicly available on [[Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) and the IBM community.

- **Rows:** 7,043 customers
- **Columns:** 21 features (including the target)
- **Target:** `Churn` — whether the customer left within the last month (`Yes` / `No`)

---

## Feature Schema

### Customer Demographics

| Column | Type | Description |
|---|---|---|
| `customerID` | string | Unique customer identifier — dropped before modelling |
| `gender` | binary | Male / Female |
| `SeniorCitizen` | binary int | 1 = senior citizen (65+), 0 = not |
| `Partner` | binary | Whether the customer has a partner (Yes / No) |
| `Dependents` | binary | Whether the customer has dependents (Yes / No) |

### Account Information

| Column | Type | Description |
|---|---|---|
| `tenure` | int | Number of months the customer has been with the company |
| `Contract` | categorical | Month-to-month / One year / Two year |
| `PaperlessBilling` | binary | Yes / No |
| `PaymentMethod` | categorical | Electronic check / Mailed check / Bank transfer (automatic) / Credit card (automatic) |
| `MonthlyCharges` | float | Current monthly bill amount ($) |
| `TotalCharges` | float | Total amount charged over the customer's lifetime ($) — has 11 missing values |

### Phone Services

| Column | Type | Description |
|---|---|---|
| `PhoneService` | binary | Whether the customer has phone service |
| `MultipleLines` | categorical | No / Yes / No phone service |

### Internet Services

| Column | Type | Description |
|---|---|---|
| `InternetService` | categorical | DSL / Fiber optic / No |
| `OnlineSecurity` | categorical | No / Yes / No internet service |
| `OnlineBackup` | categorical | No / Yes / No internet service |
| `DeviceProtection` | categorical | No / Yes / No internet service |
| `TechSupport` | categorical | No / Yes / No internet service |
| `StreamingTV` | categorical | No / Yes / No internet service |
| `StreamingMovies` | categorical | No / Yes / No internet service |

### Target

| Column | Type | Description |
|---|---|---|
| `Churn` | binary | Whether the customer churned — **Yes** (1,869) / **No** (5,174) |

---

## Class Distribution

| Class | Count | Percentage |
|---|---|---|
| No (retained) | 5,174 | 73.5% |
| Yes (churned) | 1,869 | 26.5% |

The dataset is **moderately imbalanced** but not severely so. No oversampling (e.g. SMOTE) was applied; the models handle this via class weight considerations in evaluation (F1 score used alongside AUC-ROC rather than accuracy alone).

---

## Known Data Issues

**`TotalCharges` — 11 missing values**
Some rows have `TotalCharges` recorded as a blank string `" "` rather than a number. These are customers with `tenure = 0` (new customers billed their first month). `pd.to_numeric(..., errors='coerce')` converts these to `NaN`, and they are filled with the column median before modelling.

**`customerID`**
A string identifier with no predictive value. Dropped immediately after loading.

**No nulls elsewhere**
All other 20 columns are complete with no missing values.

---

## Feature Distributions (Key Stats)

| Feature | Mean / Distribution |
|---|---|
| tenure | Mean: 32.4 months · Range: 0–72 |
| MonthlyCharges | Mean: $64.76 · Range: $18.25–$118.75 |
| TotalCharges | Mean: $2,283 · Range: $18.80–$8,685 |
| SeniorCitizen | 16.2% are senior citizens |
| Contract (M2M) | 55.1% of customers are month-to-month |
| InternetService (Fiber) | 43.9% have fiber optic |
| PaymentMethod (E-check) | 33.6% pay by electronic check |