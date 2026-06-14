# Data Preprocessing

All preprocessing is implemented in `telco_churn_analysis.ipynb`, cells 1–6.

---

## Step 1 — Load & Inspect

```python
df = pd.read_csv('WA_Fn-UseC_-Telco-Customer-Churn.csv')
# Shape: (7043, 21)
# Churn: No=5174, Yes=1869 → 26.5% churn rate
```

---

## Step 2 — Fix TotalCharges

`TotalCharges` is stored as a string column with 11 blank values (`" "`) for customers with zero tenure. These are coerced to `NaN` and filled with the column median.

```python
df['TotalCharges'] = pd.to_numeric(df['TotalCharges'], errors='coerce')
# 11 NaN values found
df['TotalCharges'].fillna(df['TotalCharges'].median(), inplace=True)
```

Median imputation was chosen over mean to avoid sensitivity to the right-skewed distribution of `TotalCharges`.

---

## Step 3 — Drop customerID

The `customerID` column is a non-predictive string identifier. It is removed before any further processing.

```python
df.drop('customerID', axis=1, inplace=True)
```

---

## Step 4 — Encode Target Variable

The `Churn` column is converted from `"Yes"/"No"` to `1/0`.

```python
df['Churn'] = (df['Churn'] == 'Yes').astype(int)
# Result: {0: 5174, 1: 1869}
```

---

## Step 5 — Encode Categorical Features

Categorical columns are identified and split into two groups:

**Binary columns** (2 unique values — e.g. `gender`, `Partner`, `PhoneService`, `PaperlessBilling`):
Encoded using `LabelEncoder`, producing 0/1 integer columns.

```python
binary_cols = [c for c in cat_cols if df[c].nunique() == 2]
for col in binary_cols:
    df[col] = LabelEncoder().fit_transform(df[col])
```

**Multi-value columns** (3+ unique values — e.g. `Contract`, `InternetService`, `PaymentMethod`, `MultipleLines`):
Encoded using **one-hot encoding** with `drop_first=True` to avoid multicollinearity.

```python
multi_cols = [c for c in cat_cols if df[c].nunique() > 2]
df = pd.get_dummies(df, columns=multi_cols, drop_first=True)
# Shape after encoding: (7043, 31)
```

The final feature matrix has **30 columns** (31 minus the target).

---

## Step 6 — Train / Test Split

An 80/20 stratified split is used to preserve the 26.5% churn ratio in both sets.

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
# Training rows : 5,634
# Testing rows  : 1,409
# Features      : 30
```

`random_state=42` ensures reproducibility.

---

## Step 7 — Feature Scaling

`StandardScaler` is applied to the three continuous numeric columns only (`tenure`, `MonthlyCharges`, `TotalCharges`). The scaler is **fit on the training set only** and then applied to the test set — no data leakage.

```python
scaler = StandardScaler()
X_train[num_cols] = scaler.fit_transform(X_train[num_cols])
X_test[num_cols]  = scaler.transform(X_test[num_cols])
```

Tree-based models (Random Forest, XGBoost) do not require scaling, but it is applied consistently so that Logistic Regression performs optimally in the same pipeline.

---

## Final Feature Set (30 columns)

After encoding, the 30 input features are:

**Numeric (scaled):** `tenure`, `MonthlyCharges`, `TotalCharges`

**Binary encoded:** `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `PhoneService`, `PaperlessBilling`

**One-hot encoded (multi-value columns, drop_first):**
- `MultipleLines`: `_No phone service`, `_Yes`
- `InternetService`: `_Fiber optic`, `_No`
- `OnlineSecurity`: `_No internet service`, `_Yes`
- `OnlineBackup`: `_No internet service`, `_Yes`
- `DeviceProtection`: `_No internet service`, `_Yes`
- `TechSupport`: `_No internet service`, `_Yes`
- `StreamingTV`: `_No internet service`, `_Yes`
- `StreamingMovies`: `_No internet service`, `_Yes`
- `Contract`: `_One year`, `_Two year`
- `PaymentMethod`: `_Credit card (automatic)`, `_Electronic check`, `_Mailed check`