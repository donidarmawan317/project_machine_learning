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
│  ├─ cc-fraud-detection-2023.ipynb
│  ├─ figures/            # images you want to show in README
│  └─ data/               # optional (usually ignored); keep a README.md placeholder
├─ malicious_url_detection_ML/
│  ├─ README.md
│  ├─ detecting-malicious-urls.ipynb
│  ├─ figures/
│  ├─ models/
├─ .gitignore
└─ README.md              # (this file)
```

---

## 🧭 Where to start
- **Project READMEs** (per‑project instructions):  
  - [`credit_card_fraud/README.md`](credit_card_fraud/README.md)  
  - [`malicious_url_detection_ML/README.md`](malicious_url_detection_ML/README.md)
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

## 📝 License & acknowledgements
Pick a license (e.g., MIT).  
Datasets: Kaggle (see project READMEs for specific sources).
