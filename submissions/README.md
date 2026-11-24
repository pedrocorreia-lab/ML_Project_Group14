# Kaggle submissions — Group 14

| Version | Model | Threshold | Predicted repeat | Public score | Notes |
|---|---|---|---|---|---|
| 05 | leakage rule (next purchase of the same customer ≤ 90 days) + V06 for censored rows | – | – | 0.973 | homework; **not a valid model** (uses future information through `customer_id` + `purchase_date`), reported only as a finding |
| 06 | soft voting LR + RF + ET (homework, untuned) | 0.41 | 77.3% | 0.791 | homework (`homework/ML_Group_14_Version06.csv`) |
| 07 | soft voting of 5 tuned models (LR + L1, RF, ET, GB, SVM) | 0.40 (random 5-fold OOF) | 77.3% | _to submit_ | `Project_Group14.ipynb`, section V |
| **08** | same as 07 | **0.42** (time-ordered validation, IV.2) | 75.2% | _to submit_ | **final submission** |
