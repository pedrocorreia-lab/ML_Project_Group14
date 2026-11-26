# Kaggle submissions — Group 14

| Version | Model | Threshold | Predicted repeat | Public score | Notes |
|---|---|---|---|---|---|
| 05 | leakage rule (next purchase of the same customer ≤ 90 days) + V06 for censored rows | – | – | 0.973 | homework; **not a valid model** (uses future information through `customer_id` + `purchase_date`), reported only as a finding |
| 06 | soft voting LR + RF + ET (homework, untuned) | 0.41 | 77.3% | 0.791 | homework (`homework/ML_Group_14_Version06.csv`) |
| 29 | soft voting of 5 tuned models (LR + L1, RF, ET, GB, SVM) | 0.40 (random 5-fold OOF) | 77.3% | 0.79227 | earlier notebook design, random folds (`ML_Group14_Version29.csv`) |
| 30 | same as 29 | 0.42 (time-ordered validation) | 75.2% | 0.79217 | earlier notebook design (`ML_Group14_Version30.csv`) |
| **31** | soft voting of 4 tuned finalists (SVM ×2, RF, LR, LDA), temporal design with 90-day gap and holdout | **0.43** (temporal folds, III.6) | 72.2% | _to submit_ | **current notebook, section V** (`ML_Group14_Version31.csv`); holdout F1 0.781 |

Versions 07–28 were exploratory submissions made outside this notebook. Files in this folder are named `ML_Group14_VersionXX.csv`.
