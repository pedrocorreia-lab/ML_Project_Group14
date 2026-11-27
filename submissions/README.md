# Kaggle submissions — Group 14

All 42 submissions in the order they were made (public leaderboard F1). File numbers were reused by different members before the project, so the order of submission is the reference.

**Final selections on Kaggle:** V33 (random forest, deployed by the notebook) and V31 (soft-voting ensemble chosen by the temporal folds).

| # | file | stage | model | threshold | public F1 |
|---|---|---|---|---|---|
| 1 | V01 | exploration (not documented) | not documented | – | 0.76756 |
| 2 | V02 | exploration (not documented) | not documented | – | 0.79805 |
| 3 | V03 | exploration (not documented) | not documented | – | 0.79418 |
| 4 | V04 | exploration (not documented) | not documented | – | 0.78934 |
| 5 | V04 | exploration (not documented) | not documented | – | 0.79616 |
| 6 | V05 | exploration (not documented) | not documented | – | 0.78947 |
| 7 | V06 | exploration (not documented) | not documented | – | 0.79905 |
| 8 | V07 | exploration (not documented) | not documented | – | 0.79716 |
| 9 | V08 | exploration (not documented) | not documented | – | 0.79905 |
| 10 | V09 | exploration (not documented) | not documented | – | 0.79905 |
| 11 | V10 | exploration (not documented) | not documented | – | 0.79905 |
| 12 | V11 | exploration (not documented) | not documented | – | 0.79905 |
| 13 | V12 | exploration (not documented) | not documented | – | 0.80382 |
| 14 | V13 | exploration (not documented) | not documented | – | 0.79905 |
| 15 | V14 | exploration (not documented) | not documented | – | 0.79807 |
| 16 | V05 | exploration (not documented) | leakage rule (IV.3), not a valid model | – | 0.97340 |
| 17 | V04 | exploration (not documented) | not documented | – | 0.79807 |
| 18 | V15 | exploration (not documented) | not documented | – | 0.79606 |
| 19 | V16 | exploration (not documented) | not documented | – | 0.78125 |
| 20 | V17 | exploration (not documented) | not documented | – | 0.77202 |
| 21 | V18 | exploration (not documented) | not documented | – | 0.77722 |
| 22 | V19 | exploration (not documented) | not documented | – | 0.78908 |
| 23 | V20 | exploration (not documented) | not documented | – | 0.79518 |
| 24 | V21 | exploration (not documented) | not documented | – | 0.79000 |
| 25 | V22 | exploration (not documented) | not documented | – | 0.79318 |
| 26 | V23 | exploration (not documented) | not documented | – | 0.78817 |
| 27 | V24 | exploration (not documented) | not documented | – | 0.79545 |
| 28 | V25 | exploration (not documented) | not documented | – | 0.80097 |
| 29 | V26 | exploration (not documented) | not documented | – | 0.80481 |
| 30 | V27 | exploration (not documented) | not documented | – | 0.80095 |
| 31 | V28 | exploration (not documented) | not documented | – | 0.80382 |
| 32 | V06 | homework notebook | soft voting LR + RF + ET, random folds | 0.41 | 0.79136 |
| 33 | V29 | project notebook, first design | soft voting of 5 tuned models (LR + L1, RF, ET, GB, SVM), random folds | 0.40 | 0.79227 |
| 34 | V30 | project notebook, first design | same as V29 | 0.42 | 0.79217 |
| 35 | V31 | project notebook, final design | soft voting, double weight on SVM (SVM x2, RF, LR, LDA) | 0.43 | 0.78908 |
| 36 | V32 | project notebook, final design | SVM (RBF, C=1, class_weight balanced) | 0.46 | 0.77835 |
| 37 | V33 | project notebook, final design | random forest (300 trees, min_samples_leaf 30) | 0.46 | **0.80198** |
| 38 | V34 | project notebook, final design | logistic regression (L2, C=0.1) | 0.43 | 0.77915 |
| 39 | V35 | project notebook, final design | LDA (shrinkage 0.3) | 0.39 | 0.78304 |
| 40 | V36 | project notebook, final design | soft voting, equal weights (SVM, RF, LR, LDA) | 0.48 | 0.78645 |
| 41 | V37 | project notebook, final design | stacking (LR on SVM, RF, LR, LDA) | 0.45 | 0.77694 |
| 42 | V38 | project notebook, final design | blending (combiner fitted on the most recent 20%) | 0.44 | 0.79207 |

Submissions 1–31 were exploratory files made before the notebooks were organised; their algorithms were not recorded and none is reproduced by the final notebook. Submission 16 used the identifier leakage documented in section IV.3 and is not a valid model.
Files 31–38 are written by `Project_Group14.ipynb`, section V; files 29–30 by an earlier version of the notebook (random folds).
