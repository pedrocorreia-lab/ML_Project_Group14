# ML Project 2026/2027 — 90-Day Repeat Purchase Prediction

**Course:** Machine Learning (NOVA IMS) · **Type:** Group project · **Due:** **22 Dec 2026, 17:59**
**Company (case):** Everything & Then Some, Ltd. — wholesale supplier (tools/hardware, lighting, automotive care, household goods, etc.) with very heterogeneous customer purchasing patterns.

## 1. Business Question

Will this customer make **another purchase within the next 90 days** after the current transaction?
→ Binary classification, target `repeat_purchase_90d` $\in \{0,1\}$.

## 2. Project Goals (4)

1. **Preprocessing & EDA** — clean and explore transaction data, find inconsistencies, prepare for modelling.
2. **Binary classification & optimization** — define a consistent assessment strategy, compare candidate models, feature selection, optimize the best.
3. **Kaggle competition** — predict every row of `test.csv`, submit using `sample_submission.csv` format.
4. **Additional insights (open-ended)** — e.g. feature importance & errors, ablation study, probabilities & calibration, alternative feature sets, simple analytics interface for new observations.

## 3. Data

| File | Content |
|---|---|
| `train.csv` | 6,534 purchase occasions + target `repeat_purchase_90d` |
| `test.csv` | 986 later purchase occasions, same predictors, no target |
| `clientes.csv` | *Optional* customer-level table, join via `customer_id` |
| `sample_submission.csv` | Required submission structure + simple baseline |

Each row = one customer purchase occasion. Target = 1 if same customer buys again within 90 days.

**Attribute groups**

- `ID` — row / Kaggle submission identifier
- `customer_id` — anonymized; join key for `clientes.csv`
- `purchase_date` — anonymized, temporal order and intervals preserved
- Current monetary values — totals, tax, shipping, discounts, cost
- Current purchase detail — detail count, number of invoices
- Current categoricals — payment, salesperson, zone, transport, warehouse, document series
- Historical timing — recency, tenure, prior purchase count, historical gaps
- Historical value — prior spend and summary statistics
- Rolling frequency — purchase counts over previous 30/90/180/365 days
- Rolling spend — spend over previous 30/90/180/365 days
- `random_noise` — numeric field; **assess whether it carries useful information**

## 4. Required Notebook Outline

0. **Group member contribution** — what each member did + estimated % contribution
1. **Abstract** — 200–300 words (context, goals, what was done, main results, conclusions)
2. **I. Identifying Business Needs** — goals, overall process, model assessment approach (CV, LOO, holdout…)
3. **II. Data Exploration & Preprocessing** — key insights; cleaning steps based on exploration
4. **III. Binary Classification & Optimization** — assessment strategy and metrics; feature selection (strategy + results); optimization (results + discussion); model comparison
5. **IV. Open-Ended Section** — objectives, actions, results, key takeaways. Must go **beyond** adding/removing techniques from the pipeline (e.g. a new feature selection method is *not* enough; explicitly comparing feature sets *is*)
6. **V. Deployment** — pipeline that produces reliable predictions on new data; output = the `.csv` of the best Kaggle solution

## 5. Deliverables

- Clean Jupyter notebook (or zip) with all code used to (a) decide the final solution and (b) obtain final results.
- Decision-support code that doesn't directly reach the goal: **include but comment out**.

## 6. Grading (out of 20)

| Criterion | % | Pts |
|---|---|---|
| Project structure & notebook quality | 20 | 4 |
| Data exploration & initial preprocessing | 20 | 4 |
| Classification benchmarking & optimization | 35 | 7 |
| Open-ended section | 20 | 4 |
| Deployment | 5 | 1 |
| **Extra:** public GitHub repo | – | +1 |

**Classification (7 pts) breakdown**

| Component | Pts |
|---|---|
| Kaggle performance | 1 |
| Additional preprocessing | 0.5 |
| Feature selection strategy & implementation | 1.5 |
| Modelling approach — assessment strategy (holdout, CV…) and **≥ 5 algorithms covered in class** | 2 |
| Performance assessment — rationale for metrics, interpretation | 1.5 |
| Model optimization | 1 |

**Open-ended (4 pts) breakdown**

| Component | Pts |
|---|---|
| Formulation & adequacy of objectives | 0.5 |
| Difficulty of tasks | 1 |
| Correctness / efficiency of implementation | 1 |
| Discussion of results | 1 |
| Alignment between results and stated objectives | 0.5 |

**Other grading notes**

- *Structure & quality:* readable by a first-time reader; every cell has a clear purpose; good intros/conclusions per section.
- *EDA:* only visualizations that address the problem; explain rationale for each cleaning step.
- *Deployment:* test data must go through exactly the steps implemented earlier.
- Grade also considers writing quality, clarity, conciseness, correctness, efficiency, and a **comparison with peer groups**.

## 7. Rules & Restrictions

**Deadlines**
- Late: **−1 point/day**. Early: **+0.15 points/day** (max +1).

**Allowed / forbidden**
- Models: own implementations or **vanilla scikit-learn, TensorFlow, Keras, PyTorch (skorch), Transformers**.
- **Forbidden:** Lazy Predict and similar AutoML (e.g. Feature Tools, TSFresh).
- Automated profiling (ydata, pandas-profiling): only observations with visible impact (acted-upon insights) count.

**Notebook requirements**
- Only steps/results **present in submitted notebooks** are considered.
- Everything must have a clear purpose — no redundant content, **no theory explanations** of class topics.
- Re-run the whole notebook from the start before submitting (GridSearch cell may be commented, but run the final model with the GS parameters in a separate cell).
- Notebooks must run start-to-finish without interruption — otherwise **severe penalty**.
- Extra tests not in the clean notebook → submit code via the separate submission form.

**Integrity**
- Code goes through plagiarism and AI-generation checks.
- Sources: peer-reviewed journals only (no Medium/TowardsDataScience); **do not cite ChatGPT/any LLM**.
- Must submit to Kaggle to get points for that component.

**Discussion**
- Presentation order is set by the professors at the start; not attending = **0**.
- Don't include techniques/algorithms you can't explain — you'll be asked in the discussion.
- "Finished is better than perfect."

## 8. Quick Checklist

- [ ] Contribution table (members + % each)
- [ ] Abstract (200–300 words)
- [ ] EDA with only actionable insights; check `random_noise`; decide on `clientes.csv` join
- [ ] Assessment strategy defined (respect temporal order — dates are preserved)
- [ ] ≥ 5 class-covered algorithms compared
- [ ] Feature selection + hyperparameter optimization
- [ ] Kaggle submission made
- [ ] Open-ended section beyond "add a technique"
- [ ] Deployment pipeline → final `.csv`
- [ ] Notebook runs top-to-bottom; GitHub repo public (+1)
- [ ] Submit by **22 Dec 2026, 17:59**
