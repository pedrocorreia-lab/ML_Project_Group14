# 90-Day Repeat Purchase Prediction — ML Project Group 14

Machine Learning 2026/2027, NOVA IMS. Group 14: Ana Patrícia Gil (20260624), João Guerra (20260652), Pedro Correia (20260638).

**Question:** after a purchase at *Everything & Then Some, Ltd.*, will the same customer buy again within 90 days (`repeat_purchase_90d`)?

## Repository

```
Project_Group14.ipynb   final notebook (sections I–V), runs top to bottom
data/                   put the Kaggle files here (train.csv, test.csv, clientes.csv, sample_submission.csv); not included
submissions/            Kaggle files (VersionXX.csv) and their log (README.md)
homework/               earlier homework on the same data (read only)
docs/                   project handout and summary
```

## How to run

```
pip install numpy pandas scipy scikit-learn matplotlib seaborn jupyter
jupyter nbconvert --to notebook --execute Project_Group14.ipynb
```

Runs in about 5 minutes on a laptop (hyperparameter searches are commented out; their results are written in the notebook). `RANDOM_STATE = 42` everywhere. Tested with Python 3.10 and scikit-learn 1.6.

## Approach

- **Preprocessing:** fixed cleaning rules (placeholders, impossible values, inconsistent derived mean, empty rows), two engineered features, and a scikit-learn `Pipeline` (imputation, rare/unseen-level grouping, one-hot, `log1p`, min-max) refitted inside every split.
- **Feature selection:** filter (relevance + redundancy), wrapper (RFE) and embedded (L1) compared on 20 paired splits; L1 used for the linear model.
- **Models:** logistic regression, decision tree, KNN, naive Bayes, SVM, MLP, random forest, extra trees and gradient boosting compared on the same 5 folds; the top five tuned with randomized search and combined by soft voting.
- **Open-ended section:** random vs customer-grouped vs temporal validation (how optimistic is random CV, does the model ranking or the threshold change) and an ablation study by group of variables.
- **Result:** out-of-fold F1 0.763 / ROC-AUC 0.797 (baseline "always 1": F1 0.717). Final submission: `submissions/Version08.csv`.

Only scikit-learn models are used (no AutoML, no external boosting libraries).
