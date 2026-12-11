# 90-Day Repeat Purchase Prediction — ML Project Group 14

Machine Learning 2026/2027, NOVA IMS. Group 14: Ana Patrícia Gil (20260624), João Guerra (20260652), Pedro Correia (20260638).

**Question:** after a purchase at *Everything & Then Some, Ltd.*, will the same customer buy again within 90 days (`repeat_purchase_90d`)?

## Repository

Public repository: https://github.com/pedrocorreia-lab/ML_Project_Group14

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

Runs in about 15 minutes on a laptop (the final grid search is commented out; its results are written in the notebook). `RANDOM_STATE = 42` everywhere. Tested in the course environment (`environment.yml` of the practicals: Python 3.13, scikit-learn 1.9, pandas 3.0).

## Approach

- **Assessment design** (model-selection workflow of the practical classes, weeks 5–6): the most recent 20% of the purchases are a holdout scored once at the end; a 90-day gap separates it from the development rows; every decision is taken on five expanding-window temporal folds with the same gap. Random and customer-grouped folds appear only as contrasts.
- **Preprocessing:** fixed cleaning rules (placeholders, impossible values, inconsistent derived mean, empty rows), two engineered features, and a scikit-learn `Pipeline` (imputation, rare/unseen-level grouping, one-hot, `log1p`, min-max) refitted inside every fold. Imputers, scalers, capping and `clientes.csv` are compared on the temporal folds.
- **Feature selection:** filter, wrapper (RFE), embedded (L1), combinations of the three families and PCA.
- **Models:** twelve algorithms covered in class (logistic regression, naive Bayes, LDA, KNN, decision tree, bagging, random forest, AdaBoost, gradient boosting, histogram gradient boosting, MLP, SVM), one setting at a time; four finalists tuned by grid search and estimated with nested cross-validation; voting, stacking and blending compared.
- **Open-ended section:** which validation design best predicted the holdout, whether it would change the chosen model, and an ablation study by group of variables.
- **Result:** finalists within the noise on the temporal folds (F1 0.742–0.746); the soft-voting ensemble chosen by the folds scores F1 0.781 / AUC 0.802 on the holdout (always predicting a repeat: 0.753). The random forest was best on both later-period checks (holdout F1 0.783, Kaggle public F1 0.802) and is the deployed model: `submissions/ML_Group14_Version33.csv`. All eight candidate files (V31–V38) are written by the notebook.

Only scikit-learn models are used (no AutoML, no external boosting libraries).

## Use of AI assistance

An AI coding assistant (Claude, by Anthropic) was used during the project to help write and review code, run the notebook, and edit the text. This is also recorded in the commit history (`Co-Authored-By` lines). The group decided on the problem framing, the assessment design, the methods and the final model, checked the results, and can explain every step of the notebook. The assistant is not cited as a source: all methodological choices follow the course materials.
