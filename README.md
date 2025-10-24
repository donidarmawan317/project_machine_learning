# ML Projects

This repository contains **two projects** housed in the same folder (monorepo style):

- **`credit_card_fraud/`** – Credit Card Fraud Detection (2023)  
- **`malicious_url_detection_ML/`** – Detecting Malicious URLs (SVMLight day-split)

Each project has its own notebook and README. The root README gives you a quick overview, links, and common workflows.

---

## 📂 Repository Structure
```
PROJECT_MONOREPO/
├─ credit_card_fraud/
│  ├─ README.md
│  ├─ EXPLANATION.md
│  ├─ cc-fraud-detection-2023.ipynb
│  ├─ figures/            # images you want to show in README
│  ├─ models/             # saved models (usually ignored or tracked with LFS)
│  └─ data/               # optional (usually ignored); keep a README.md placeholder
├─ malicious_url_detection_ML/
│  ├─ README.md
│  ├─ EXPLANATION.md
│  ├─ detecting-malicious-urls.ipynb
│  ├─ figures/
│  ├─ models/
│  └─ cache/              # created when you run the notebook; ignored
├─ .gitignore
├─ .gitattributes         # optional: Git LFS for large binaries
└─ README.md              # (this file)
```

---

## 🧭 Where to start
- **Project READMEs** (per‑project instructions):  
  - [`credit_card_fraud/README.md`](credit_card_fraud/README.md)  
  - [`malicious_url_detection_ML/README.md`](malicious_url_detection_ML/README.md)

- **Detailed cell-by-cell walkthroughs:**  
  - [`credit_card_fraud/EXPLANATION.md`](credit_card_fraud/EXPLANATION.md)  
  - [`malicious_url_detection_ML/EXPLANATION.md`](malicious_url_detection_ML/EXPLANATION.md)

---

## 🖼️ Embedding images in per‑project README
Place PNGs under each project's `figures/` and use **relative paths**:

```md
![PR Curve](figures/precision_recall_curve.png)
![Class Distribution](figures/class_distribution.png)
```

From the **root README**, reference them through the project path:

```md
![Fraud PR Curve](credit_card_fraud/figures/precision_recall_curve.png)
```

---

## 🧪 Environments
Keep **separate environments** or `requirements.txt` for each project:

```
credit_card_fraud/requirements.txt
malicious_url_detection_ML/requirements.txt
```

Example install:
```bash
python -m venv .venv
source .venv/bin/activate  # (Windows: .venv\Scripts\activate)
pip install -r credit_card_fraud/requirements.txt
```

---

## 🗂️ Git ignore strategy
- A **root `.gitignore`** covers common Python/Jupyter/OS files.  
- Each project also has a **local `.gitignore`** for project‑specific folders (e.g., `models/`, `cache/`, `data/`).  
- Git respects nested `.gitignore` files; rules in a deeper folder can **override** or refine the root rules.

If you need to keep empty dirs (e.g., `models/` when empty), add a `.gitkeep` or `README.md` inside the folder.

---

## 📦 Large files (optional)
For large artifacts (e.g., `*.pkl`, `*.joblib`, large PNGs), consider **Git LFS**:

```bash
git lfs install
git lfs track "*.pkl" "*.joblib"
git add .gitattributes
git commit -m "Track model artifacts with LFS"
```

> If you don’t want to use LFS, keep models out of the repo and publish only code + plots.

---

## 🔧 Common commands
```bash
# First-time
git init
git add .
git commit -m "Initial commit: monorepo skeleton"

# Add project files later
git add credit_card_fraud/**/*.py credit_card_fraud/**/*.ipynb
git commit -m "Add credit_card_fraud notebook and docs"

# Push
git branch -M main
git remote add origin <your-remote-url>
git push -u origin main
```

---

## 📝 License & acknowledgements
Pick a license (e.g., MIT).  
Datasets: Kaggle (see project READMEs for specific sources).
