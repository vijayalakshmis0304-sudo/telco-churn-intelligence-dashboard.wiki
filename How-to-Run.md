# How to Run

---

## Option A — Google Colab (Recommended)

No local setup required. Everything runs in the cloud.

**1. Open the notebook in Colab**

Go to [[colab.research.google.com](https://colab.research.google.com/)](https://colab.research.google.com) → File → Upload notebook → select `telco_churn_analysis.ipynb`

Or click **Open in Colab** if the badge is present in the README.

**2. Upload the dataset**

In the Colab left sidebar, click the 📁 Files icon → Upload → select `WA_Fn-UseC_-Telco-Customer-Churn.csv`

Alternatively, load directly from Kaggle using the Kaggle API:

```python
# In a Colab cell
!pip install kaggle -q
from google.colab import files
files.upload()  # Upload your kaggle.json API key

!mkdir -p ~/.kaggle && cp kaggle.json ~/.kaggle/ && chmod 600 ~/.kaggle/kaggle.json
!kaggle datasets download -d blastchar/telco-customer-churn
!unzip telco-customer-churn.zip
```

**3. Run all cells**

Runtime → Run all (or `Ctrl+F9`)

The first cell installs `xgboost` and `shap` automatically. Total runtime is approximately 2–4 minutes.

**4. Download outputs**

After running, the Files panel will show the generated CSVs and PNGs. Right-click each file → Download, or use:

```python
from google.colab import files
files.download('churn_predictions.csv')
files.download('model_comparison.csv')
files.download('feature_importance_shap.csv')
```

---

## Option B — Local Setup

**Requirements:** Python 3.10+, pip

**1. Clone the repository**

```bash
git clone https://github.com/your-username/telco-churn-prediction.git
cd telco-churn-prediction
```

**2. Create a virtual environment (recommended)**

```bash
python -m venv venv

# Activate:
# macOS / Linux:
source venv/bin/activate
# Windows:
venv\Scripts\activate
```

**3. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost shap scipy jupyter
```

Or if a `requirements.txt` is present:

```bash
pip install -r requirements.txt
```

**4. Add the dataset**

Place `WA_Fn-UseC_-Telco-Customer-Churn.csv` in the root of the project directory (same level as the notebook).

**5. Launch Jupyter**

```bash
jupyter notebook telco_churn_analysis.ipynb
```

**6. Run all cells**

Kernel → Restart & Run All

---

## Option C — View the Dashboard Only

If you just want to explore the results without running the notebook:

1. Download or clone the repo
2. Open `telco_churn_dashboard.html` in any modern browser (Chrome, Firefox, Edge, Safari)
3. No server, no installation, no dependencies

The dashboard is entirely self-contained. All data is hardcoded from the notebook's output.

---

## Reproducing Exact Results

All random operations use `random_state=42`. To reproduce:

- Train/test split: `train_test_split(..., random_state=42, stratify=y)`
- Logistic Regression: `LogisticRegression(random_state=42, max_iter=1000)`
- Random Forest: `RandomForestClassifier(random_state=42)`
- XGBoost: `XGBClassifier(eval_metric='logloss', random_state=42)`

With the same dataset and `random_state=42`, results should be bit-for-bit identical.

---

## Expected Outputs

After a full run, the following files will be created:

```
model_comparison.csv          ← Model AUC-ROC and F1 scores
churn_predictions.csv         ← Test set predictions + risk tiers
feature_importance_shap.csv   ← SHAP values for all features
eda_overview.png              ← 4-panel EDA chart
correlation_heatmap.png       ← Feature correlation matrix
roc_curve.png                 ← ROC curves (all 3 models)
shap_bar.png                  ← SHAP bar chart (global importance)
shap_dot.png                  ← SHAP beeswarm dot plot
confusion_matrix.png          ← XGBoost confusion matrix
```

---

## Troubleshooting

**`ModuleNotFoundError: No module named 'xgboost'`**
Run `pip install xgboost shap` in your terminal (or the first notebook cell handles this on Colab).

**`FileNotFoundError: WA_Fn-UseC_-Telco-Customer-Churn.csv`**
The CSV must be in the same directory as the notebook. Check the filename exactly — including the underscores and dashes.

**`TotalCharges` NaN warning**
Expected behaviour. The notebook intentionally coerces 11 blank values to NaN and fills with median. Not an error.

**Charts not displaying locally**
Ensure `matplotlib` is installed and your Jupyter environment supports inline display (`%matplotlib inline` is set automatically in the notebook).