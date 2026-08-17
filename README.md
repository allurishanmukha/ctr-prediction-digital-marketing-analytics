# CTR Prediction & Digital Marketing Analytics

Individual project for MARK 7366 (Digital Marketing Analytics), University of Houston, Fall 2025 — predicting click-through rate (CTR) and identifying the key drivers of online ad engagement using machine learning and visualization.

## Problem Statement

Online advertising generates millions of impressions, but only a small fraction convert into clicks. This project asks: **which factors influence user click behavior, and how accurately can machine learning predict clicks?** — with the goal of turning that into concrete recommendations for ad targeting, timing, and budget allocation.

## Dataset

A 1.2M-row subset of the [Avazu CTR Prediction dataset](https://www.kaggle.com/c/avazu-ctr-prediction) (Kaggle): 1,000,000 training rows / 200,000 test rows, 24 features covering device attributes, app/site category, banner position, and timestamp, with `click` (0/1) as the target.

## Methodology

- Dropped non-informative ID-like columns; extracted hour-of-day and engineered a `time_of_day` segment (Morning/Afternoon/Evening/Night).
- One-hot encoded high-cardinality categoricals with a capped category count, standardized numeric features, and combined preprocessing into a single `ColumnTransformer`.
- Trained three models on an 80/20 stratified train/validation split inside a unified scikit-learn pipeline: Logistic Regression (linear baseline), Random Forest, and XGBoost.
- Evaluated all models on AUC, accuracy, precision, recall, and F1, plus ROC curve comparison and Random Forest feature importance.
- Built Tableau dashboards (CTR Overview, Model Performance) to visualize CTR by time of day, device, banner position, and app/site category.

**Tools:** Python (pandas, scikit-learn, XGBoost, Matplotlib), Tableau.

## Model Results

| Model | AUC | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| Logistic Regression | 0.666 | 0.580 | 0.231 | 0.692 | 0.346 |
| Random Forest | 0.718 | 0.643 | 0.266 | 0.694 | 0.385 |
| XGBoost | 0.726 | 0.841 | 0.533 | 0.096 | 0.163 |

XGBoost achieved the strongest ranking power (highest AUC/accuracy) but is very conservative in flagging positive clicks (low recall). Random Forest delivered the best balance of recall and F1 across all three models. Logistic Regression gave the highest recall but weaker overall discrimination.

## Key Insights

- CTR is highest at **Night** (16.1%) and **Morning** (14.6%) — the two strongest windows for ad delivery.
- **Mobile devices** had the highest CTR at 22.8%, well above other device types.
- **Top/mid banner positions** consistently outperformed lower placements.
- App and site category drove large CTR swings — Tech, Automotive, and Entertainment site categories, and specific app categories, showed materially higher engagement than others (e.g., News, Real Estate lagged).
- The most predictive features were high-cardinality identifiers (C14, C17, C21, C19, C18) — latent behavioral/traffic signals not captured by the simpler contextual features alone.

## Recommendations

- Shift ad delivery toward night and morning windows.
- Prioritize mobile placements and top/mid banner positions.
- Reallocate budget toward high-CTR site and app categories identified in the analysis.
- Pick the model to deploy based on the business objective: XGBoost for ranking/AUC-driven bidding, Random Forest when recall and F1 (catching more true positives) matter more.

## Contents

- `CTR.ipynb` — full data prep, modeling, and evaluation notebook
- `CTR_Dashboards.twb` — Tableau workbook (CTR Overview & Model Performance dashboards)
- `CTR_Final_Report.pdf` — full written report
- `CTR_Presentation.pptx` — presentation deck
- `CTR_Project_Proposal.pdf` — original project proposal
