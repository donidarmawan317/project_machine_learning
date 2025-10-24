# Detecting Malicious URLs

> End‑to‑end, **reproducible** notebook for training and comparing classical ML models to flag malicious URLs using a large, sparse feature set. Includes class‑imbalance strategies, time‑based splits, caching, and saved artifacts (models + plots).

### Dataset

This project uses the UCSD **Detecting Malicious URLs** dataset  
(120-day ICML-09 subset; ~2.4M URLs, ~3.2M features).  
Dataset page: https://www.sysnet.ucsd.edu/projects/url/

If you use this dataset, please cite:

Ma, J., Saul, L. K., Savage, S., & Voelker, G. M. (2009).
*Identifying Suspicious URLs: An Application of Large-Scale Online Learning.*
Proceedings of the 26th International Conference on Machine Learning (ICML), Montreal, Canada.

---

## TL;DR

* **Goal:** Binary classification — is a URL *Malicious* (1) or *Benign* (0)?
* **Data:** Pre‑vectorized SVMLight files (`Day*.svm`) + a `FeatureTypes` file (millions of sparse features).
* **Split:** Days **0‑100** → train, **101‑120** → test (time‑based, avoids leakage).
* **Imbalance: Try **undersample**, **oversample**, and **class weights** (SMOTE is optional; skipped on Kaggle due to memory constraints).
* **Models:** `SGDClassifier (logistic regression)`, `RandomForest`, `XGBoost`.
* **Metrics:** ROC‑AUC, PR‑AUC, precision/recall/F1, confusion matrix, latency.
* **Artifacts:** Plots + `models/*.joblib` saved. A CSV summary of runs.

---

## How it works (high‑level)

1. **Load sparse data** from SVMLight (`Day*.svm`), with a fixed feature dimension (`N_FEATURES ≈ 3.2M`).
2. **Cache** train/test matrices to `.npz` so subsequent runs are fast.
3. **Handle class imbalance** via four strategies:

   * *Random undersampling*, *Random oversampling*, *SMOTE*, or *class weighting*.
4. **Train a small model zoo** per strategy:

   * **SGD‑LogReg** (great on huge sparse data), **Random Forest**, **XGBoost**.
5. **Evaluate** on the held‑out test days (101–120):

   * ROC‑AUC, PR‑AUC, classification report, confusion matrix, latency.
6. **Compare & pick best** by AUC (and optionally by speed), then **save**:

   * Model files, plots (PR/ROC/confusion matrix), and a `performance_comparison.csv`.

---

## What’s in the notebook (cell‑by‑cell)

### Environment & Config

* Install `imbalanced-learn` and set a known `scikit-learn` version.
* Set constants:

  * `N_FEATURES = 3_231_961`
  * `DATA_PATH = "/kaggle/input/malicious-url/url_svmlight"`
  * `DAYS_TRAIN = [0..100]`, `DAYS_TEST = [101..120]`
  * `CACHE_PATH`, `MODEL_PATH` (default to Kaggle working dirs)

### Data Loading & Caching

* Reads `FeatureTypes` (real‑valued feature indices).
* Defines `load_days(days, cache_name)`:

  * If cache exists → load sparse matrix + labels.
  * Else → read each `Day*.svm` (fixed `n_features`), stack with `scipy.sparse.vstack`, save to cache.

### Class Distribution Plot

* Visualizes benign/malicious ratios for train/test days → saves `class_distribution.png`.

### Imbalance Handling

* **Manual undersample**: drop majority to match minority.
* **Manual oversample**: duplicate minority to match majority.
* **Class Weighting**: set `class_weight="balanced"` on compatible models, or `scale_pos_weight` for XGBoost.
* **(Optional) SMOTE**: synthesizes minority samples but **densifies** arrays; we **disable it by default** on Kaggle due to high RAM/CPU usage in a 3.2M‑dimensional sparse space.

### Models

* **SGD‑LogReg** (`SGDClassifier(loss='log_loss', max_iter=1000, n_jobs=-1)`).
* **Random Forest** (`n_estimators=100, max_depth=15`).
* **XGBoost** (`tree_method='hist', n_estimators=200, learning_rate=0.1`).
* For each strategy × model:

  1. prepare resampled data, 2) fit, 3) save via `joblib`, 4) predict, 5) compute metrics, 6) record timings.

### Metrics & Plots

* **ROC‑AUC**, **PR‑AUC**, **precision/recall/F1** (class‑wise), **confusion matrix**.
* Saves per‑run results to `performance_comparison.csv`.
* Produces and saves `performance_comparison.png` (bar charts for AUCs and times).
* After selecting the **best model**, also saves:

  * `best_model_confusion_matrix.png`
  * `best_model_pr_curve.png`
  * `best_model_roc_curve.png`

### Picking the Best

* Chooses by highest **ROC‑AUC** (ties can consider **PR‑AUC** and/or **speed**).
* Loads the corresponding `models/<Model>_<Strategy>.joblib` for final plots.

> Note: A helper `predict_url(model, url_features)` is included, but it expects a **feature vector** already in the same space as the training data (because this dataset is pre‑vectorized). See the *Deployment* section if you want raw‑URL inference.

---

## Reproduce locally or on Kaggle

### Quick start (Kaggle)

1. Add the dataset that contains `FeatureTypes` and `Day*.svm` files to your notebook.
2. Run the notebook top‑to‑bottom.
3. Artifacts appear in `/kaggle/working/{cache,models}` and the listed PNGs/CSV.

### Local run (Linux/Mac/WSL)

```bash
python -m venv .venv && source .venv/bin/activate
pip install -U pip
pip install scikit-learn==1.3.0 imbalanced-learn xgboost scipy matplotlib pandas joblib
# Put data under ./data/url_svmlight with FeatureTypes + Day*.svm
export DATA_PATH=./data/url_svmlight
jupyter lab  # then open the notebook and set paths
```

> If memory is tight, reduce `DAYS_TRAIN`/`DAYS_TEST` or skip SMOTE (which densifies arrays).

---

## Results (fill after first run)

Add your numbers after you run it once.

### Results

| Strategy | Model | ROC-AUC | PR-AUC | Precision | Recall | F1-Score | Train_Time (s) | Pred_Time (ms/sample) | Sampling_Time (s) |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Random Undersampling | SGD-LogReg | 0.997300 | 0.995235 | 0.961498 | 0.978780 | 0.970062 | 8.357942 | 0.000377 | 1.076438 |
| Random Undersampling | Random Forest | 0.955065 | 0.923525 | 0.897223 | 0.660180 | 0.760662 | 748.645415 | 0.015445 | 1.076438 |
| Random Undersampling | XGBoost | 0.998777 | 0.997899 | 0.973062 | 0.985706 | 0.979343 | 667.299320 | 0.785358 | 1.076438 |
| Random Oversampling | SGD-LogReg | 0.997331 | 0.995310 | 0.963038 | 0.978130 | 0.970525 | 17.389974 | 0.000333 | 1.653361 |
| Random Oversampling | Random Forest | 0.971619 | 0.950339 | 0.938279 | 0.818044 | 0.874046 | 1232.999665 | 0.015807 | 1.653361 |
| Random Oversampling | XGBoost | 0.998782 | 0.997912 | 0.972865 | 0.985338 | 0.979062 | 785.814807 | 0.787935 | 1.653361 |
| Class Weighting | SGD-LogReg | 0.997304 | 0.995269 | 0.962430 | 0.978325 | 0.970312 | 12.487927 | 0.000326 | 0.000000 |
| Class Weighting | Random Forest | 0.975704 | 0.955463 | 0.939731 | 0.796066 | 0.861953 | 1244.171769 | 0.014922 | 0.000000 |
| Class Weighting | XGBoost | 0.998787 | 0.997906 | 0.972433 | 0.985771 | 0.979057 | 750.255394 | 0.777216 | 0.000000 |


* **Winner:** `<Model>` with `<Strategy>` (best ROC‑AUC = **…**; PR‑AUC = **…**).
* See saved plots: `performance_comparison.png`, `best_model_*` images.

> Note: **SMOTE** was intentionally skipped on Kaggle due to memory constraints with 3.2M‑dimensional sparse features.

---

* This dataset is **already vectorized**; there’s no raw‑URL → features pipeline in the notebook. A model pushed to HF *without* a featurizer isn’t directly usable by others.
* Two good patterns:

  1. **Code‑first (recommended now):** Put the notebook + a `requirements.txt` and your `models/*.joblib` in a GitHub repo (or store large files in *Releases* or with Git LFS). Include this README.
  2. **Model‑first (later):** Build a **raw‑URL featurizer** (e.g., char‑n‑gram TF‑IDF or learned features), wrap it with the classifier in a `skops`/`joblib` pipeline, then:

     * Upload to **Hugging Face Model Hub** with a **Model Card**.
     * (Optional) Create a **Gradio** demo in **HF Spaces** so people can paste a URL and see predictions.


```
---

## Limitations & ethics

* **Concept drift:** Attack patterns change; retrain on recent data.
* **Class imbalance:** Keep an eye on false negatives (missed attacks) vs false positives (blocked good links).
* **Dataset bias:** The Kaggle corpus may not reflect your domain’s traffic.
* **Responsible use:** Use as a **screening tool**, not a sole decision‑maker. Provide human‑in‑the‑loop review for flagged links.

---

# Detailed Code Walkthrough (with reviewer notes)

Below I map the core cells/sections in your notebook to **what they do**, **why it matters**, and **what to watch out for**. This doubles as speaking notes and inline documentation for readers who want depth.

## 0) Key constants — quick explainer

* `N_FEATURES = 3_231_961`
  **What:** The dimensionality of the sparse feature space expected by `load_svmlight_file`.
  **Why:** SVMLight files only store *non‑zero* indices; specifying a fixed `n_features` guarantees consistent shapes across all days.
  **Gotcha:** If `N_FEATURES` is too small, later files with higher feature IDs will error; too large wastes memory but is safe.

* `DATA_PATH = "/kaggle/input/malicious-url/url_svmlight"`
  **What:** Directory containing `FeatureTypes` and `Day0.svm … Day120.svm`.
  **Why:** Ensures reproducibility; the loader reads from here and caches to `/kaggle/working`.

* `DAYS_TRAIN = 0–100`, `DAYS_TEST = 101–120`
  **What:** Time‑based split by day index.
  **Why:** Avoids look‑ahead leakage; test data is strictly *later in time* than train.

* Cache/model dirs: `/kaggle/working/{cache,models}`
  **What:** Speeds up reruns (cached `.npz` matrices) and stores artifacts (`.joblib`, plots).
  **Why:** Kaggle sessions are ephemeral; persisting inside `working` lets you download results.

## 1) Environment setup

* Installs `imbalanced-learn`, ensures a stable `scikit‑learn` version.
* **Why:** Reproducible behavior across runs; SMOTE and samplers live in imblearn.

**Reviewer note:** Pin versions in `requirements.txt` (e.g., `scikit‑learn==1.3.0`, `imbalanced‑learn==0.11.*`, `xgboost==2.*`).

## 2) Imports & configuration

* Imports `numpy`, `pandas`, `scipy.sparse`, plotting libs, `sklearn` models/metrics, `xgboost`, and joblib.
* Seeds RNGs (`random_state`) for repeatable splits and models.

**Reviewer note:** Also seed `numpy` and Python `random` in one place; log the seeds to results CSV.

## 3) Load `FeatureTypes`, define cached loaders, and load data

* Reads `FeatureTypes` to know which indices are real‑valued (optional but useful).
* Defines `load_days(days, cache_name)` that:

  1. Checks for a cached `.npz` pair `(X_sparse, y)`; if found, loads.
  2. Otherwise loops `Day{d}.svm` with `load_svmlight_file(..., n_features=N_FEATURES)`, stacks with `vstack`, and saves cache.

**Why:** Sparse matrices are expensive to parse repeatedly; caching saves minutes per run.
**Gotcha:** SMOTE requires dense arrays; use it sparingly on subsets (see §5).

## 4) Basic stats & class distribution

* Computes shape, class counts, and plots benign vs malicious ratios per split.
* **Why:** Confirms imbalance severity and that train/test are similarly distributed.

**Reviewer note:** Add *positive rate* (malicious %) text labels to the bars; surface the ratio in the README.

## 5) Imbalance handling utilities

* `manual_undersample(X, y)` and `manual_oversample(X, y)`; optional **SMOTE** pipeline.
* **Why:** Under severe imbalance, naive models maximize accuracy by predicting the majority class.
* **Gotchas:**

  * **SMOTE** densifies arrays → huge memory cost in a 3.2M‑dimensional space. Prefer class weights or calibrated thresholds for linear models.
  * Keep an untouched validation slice when testing resamplers to avoid target leakage via duplicated samples.

## 6) Model zoo

* **SGDClassifier(loss='log_loss')** (linear, great for high‑dim sparse data).
* **RandomForestClassifier** (bagged trees; robust but memory‑heavy on sparse inputs).
* **XGBoost** (with `tree_method='hist'`, modest `n_estimators`).

**Reviewer note:** Add `CalibratedClassifierCV` for the linear model if you’ll use thresholds/costs. For XGBoost, expose `max_depth`, `min_child_weight`, `subsample`, `colsample_bytree`, and leverage **early stopping** on a time‑ordered validation set.

## 7) Training loop & result logging

* Iterates over **sampling strategies × models**:

  1. Prepare (re)sampled `X_train, y_train`.
  2. Fit model and serialize to `models/<Model>_<Strategy>.joblib`.
  3. Predict on *held‑out* test (`proba` + `label`).
  4. Compute **ROC‑AUC**, **PR‑AUC**, precision/recall/F1, confusion matrix.
  5. Record **train time** and **per‑sample inference latency**.
  6. Append to a list that becomes `performance_comparison.csv`.

**Why:** Creates a reproducible leaderboard to justify model choice.
**Gotchas:** Keep the random seeds stable; ensure timing excludes disk I/O; confirm the test window is never used for tuning.

## 8) Comparison plots

* Bar charts for AUCs and timings; confusion matrix; PR and ROC curves for the **best** model.
* **Why:** Visuals are critical for a quick read and for presentations.

**Reviewer note:** Consider adding a **precision‑at‑k** curve (or recall at fixed precision) and a **calibration plot**; these are often more actionable in security.

## 9) Scalability & caching checks

* Detects which model files already exist; skips retraining as needed.
* **Why:** Saves compute in iterative experiments.

**Reviewer note:** Add an experiment tag (dataset hash + seed + git commit) to the CSV for traceability.

---


**Refinements to focus it further:**

1. **Prioritize the linear baseline.** On 3.2M‑dim sparse text‑like features, `SGDClassifier` with class weights + (optional) calibration is often the best speed/quality trade‑off.
2. **Trim the forest.** Random Forests on ultra‑sparse, ultra‑high‑dim inputs bring memory overhead and slow inference. Keep a single tuned RF run or drop it.
3. **Tune XGBoost with early stopping** on a small rolling validation set instead of running many fixed configs.
4. **Time‑series CV.** If you expand, use a 3‑fold rolling split (e.g., `TimeSeriesSplit`) rather than random CV to respect chronology.
5. **Decision‑threshold analysis.** Add curves/tables at fixed precision (e.g., 98%) to show expected recall and alert volume.

---

# Glossary (for readers)

* **SVMLight format:** Sparse row storage where each line holds `label index:value index:value ...` for non‑zero features only.
* **N_FEATURES:** Total width of the feature space (highest possible index + 1). Must be fixed to correctly shape sparse matrices.
* **Class imbalance:** One class (benign) dominates; naive accuracy is misleading. Use PR‑AUC and class‑aware metrics.
* **PR‑AUC vs ROC‑AUC:** PR‑AUC is more informative under imbalance, emphasizing performance on the positive (malicious) class.
* **SMOTE:** Synthetic Minority Over‑sampling Technique; creates new positives from nearest neighbors — excellent for tabular, risky for huge sparse text.
* **Calibration:** Adjusting predicted probabilities to match observed frequencies (e.g., Platt/Isotonic via `CalibratedClassifierCV`).

---
