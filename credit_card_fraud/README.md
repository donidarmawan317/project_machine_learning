# Credit Card Fraud Detection (2023)

A clean, reproducible pipeline for detecting fraudulent credit card transactions. The notebook builds an end‑to‑end workflow: EDA, robust preprocessing, imbalance handling, multiple models, hyperparameter tuning, decision‑threshold optimization, and artifact export (plots + serialized models).

---

## ✨ Highlights
- **Dataset**: 2023 credit card transactions (Kaggle path used in code).  
- **Preprocessing**: Train/test split (stratified), `RobustScaler` (fit on train only).  
- **Imbalance handling**: `SMOTE` on **training set only**; class weights for some models.  
- **Models**: Logistic Regression, Random Forest, XGBoost, Bagging.  
- **Tuning**: `RandomizedSearchCV` (fast), then refit on full resampled train.  
- **Thresholding**: Optimize decision threshold via PR curve to maximize **F1**.  
- **Evaluation**: F1, ROC‑AUC, PR curves, confusion matrices.  
- **Artifacts**: Saved plots (`*.png`) and models (`*_model.pkl`).

---

## 📁 Project Structure
```
cc-fraud-detection-2023/
├─ cc-fraud-detection-2023.ipynb
├─ figures                        
└─ README.md
```

> The notebook saves figures to the working directory; you can move them into `figures/` for a tidier repo.

---

## ⚙️ Environment
- Python 3.9+
- `pandas`, `numpy`, `matplotlib`, `seaborn`
- `scikit-learn==1.2.2`
- `imbalanced-learn==0.10.1`
- `xgboost==1.7.6`
- `joblib`, `cloudpickle`, `dill`

Install (example):
```bash
pip install -U pandas numpy matplotlib seaborn \
  scikit-learn==1.2.2 imbalanced-learn==0.10.1 xgboost==1.7.6 \
  joblib cloudpickle dill
```

---

## 🚀 Quickstart
1. Put the dataset CSV on your machine (or use Kaggle paths in the notebook).  
2. Open and run `cc-fraud-detection-2023.ipynb` top‑to‑bottom.  
3. Check generated plots and `*_model.pkl` files.

**Note on paths**: Update the CSV path in the **Data Loading** cell if not using Kaggle (`/kaggle/input/...`).

---

## 🧠 Methodology (Short)
1. **EDA**: Class distribution, feature distributions (V1–V28), correlations, and a PCA view.  
2. **Split**: Stratified 80/20 train/test.  
3. **Scale**: `RobustScaler` fitted on train; transform train/test.  
4. **Balance**: `SMOTE` applied to *train only*.  
5. **Train baselines**: LR / RF / XGB / Bagging.  
6. **Tune**: Randomized search on a subsample (speed), refit on full train‑resampled.  
7. **Threshold**: Optimize threshold by F1 using PR curve on held‑out data.  
8. **Explainability**: Feature importances (tree‑based).  
9. **Compare**: Metrics table and combined PR curves.

---

## 📊 Results

### Baseline (before tuning)

| Model               | Accuracy | Precision (weighted) | Recall (weighted) | F1 (weighted) |
|---------------------|:--------:|:--------------------:|:-----------------:|:-------------:|
| Logistic Regression |  0.96    |         0.97         |       0.96        |     0.96      |
| Random Forest       |  1.00    |         1.00         |       1.00        |     1.00      |
| XGBoost             |  1.00    |         1.00         |       1.00        |     1.00      |
| Bagging             |  1.00    |         1.00         |       1.00        |     1.00      |

*Support (test set): 113,726 samples — class 0: 56,863, class 1: 56,863.*

### After tuning

| Model        | Accuracy | Precision (weighted) | Recall (weighted) | F1 (weighted) | ROC AUC |
|--------------|:--------:|:--------------------:|:-----------------:|:-------------:|:------:|
| LR_tuned     |  0.96    |         0.97         |       0.96        |     0.96      | 0.9935 |
| RF_tuned     |  1.00    |         1.00         |       1.00        |     1.00      | 1.0000 |
| XGB_tuned    |  1.00    |         1.00         |       1.00        |     1.00      | 1.0000 |
| Bagging_tuned|  1.00    |         1.00         |       1.00        |     1.00      | 1.0000 |

*Support (test set): 113,726 samples — class 0: 56,863, class 1: 56,863.*

## 🧪 Load & Predict (Example)
```python
import cloudpickle as cp
import pandas as pd

with open("models/RF_tuned_model.pkl", "rb") as f:
    model = cp.load(f)

# X_test_scaled should use the same RobustScaler as training
proba = model.predict_proba(X_test_scaled)[:, 1]
preds = (proba > 0.5).astype(int)   # or use your optimized threshold
```

---

## ✅ Good Practices
- Avoid **data leakage**: fit scalers/SMOTE on **train only**.  
- Prefer **F1** / **PR metrics** for imbalanced data.  
- Choose thresholds based on business needs (precision vs recall).  
- Pin library versions and keep seeds for reproducibility.

---

## 🙏 Acknowledgements
- Dataset: Kaggle – Credit Card Fraud Detection (2023).  
- Libraries: scikit‑learn, imbalanced‑learn, XGBoost.

## 📜 License
MIT (or your choice).
