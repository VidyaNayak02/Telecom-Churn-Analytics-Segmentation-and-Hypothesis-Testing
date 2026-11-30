# Churn Prediction Models

Notebooks 01 to 05 in this repo explain **what is associated with churn**. This folder **predicts it**: two models are trained on the cleaned IBM Telco data to find which customers are likely to leave, and then compared on the same held-out test set.

| Model | Notebook | Role |
|---|---|---|
| Logistic Regression | `logistic_regression.ipynb` | Main model: simple and explainable |
| Random Forest | `random_forest.ipynb` | Comparison model: checks whether a more complex model does better |

## Results at a Glance

Both models were evaluated on the same test set: 1,409 customers, of whom 374 (26.5%) actually churned.

| Metric (churners = positive class) | Logistic Regression | Random Forest |
|---|---|---|
| ROC-AUC | 0.839 | 0.842 |
| Recall | 0.78 | 0.78 |
| Precision | 0.51 | 0.53 |
| F1 | 0.61 | 0.63 |
| Accuracy | 0.74 | 0.76 |

**Takeaway:** the two models perform almost the same (ROC-AUC 0.84 for both). Because a more complex model brought no real gain, logistic regression is kept as the main model: it is easier to explain, and its coefficients show which features raise or lower churn risk.

**Baseline for comparison:** a model that always predicts "no churn" is about 73.5% accurate but catches no churners (ROC-AUC 0.50). Both models beat this clearly.

## Data and Setup (same for both models)

- **Data:** `telco_cleaned.csv` from `data/` (7,043 customers), created by notebook 01.
- **Target:** `Churn_flag` (1 = churned, 0 = stayed).
- **Columns removed from the features:**

| Column | Why removed |
|---|---|
| `customerID` | An identifier, not a feature |
| `Churn` | Same information as the target (data leakage) |
| `tenure_band` | Derived from `tenure`, so it adds nothing new |
| `TotalCharges` | About `tenure × MonthlyCharges`, so largely redundant |

- **Encoding:** text columns converted to 0/1 columns with `pd.get_dummies(drop_first=True)`.
- **Split:** 80% train and 20% test (`test_size=0.2`), stratified so both parts keep the 26.5% churn rate, `random_state=42` for repeatable results.
- **Class imbalance:** `class_weight="balanced"` in both models, so the smaller churn group gets more attention.

## Logistic Regression

- **Settings:** `max_iter=1000`, `class_weight="balanced"`.
- **Outputs in the notebook:** ROC-AUC, classification report, confusion matrix, ROC curve, and a plot of the top 10 features.
- **Result:** the model correctly identified 290 of the 374 churners in the test set (78% recall). About half of the customers it flags really churn (51% precision), so the rest are false alarms.

**What drives churn in the model** (holding the other features fixed, compared with the reference group):
- **Fiber optic internet** is the strongest feature that raises churn risk, compared with DSL.
- **Two-year and one-year contracts** are the strongest features that lower it, compared with month-to-month.
- Electronic check payment, paperless billing, and streaming services also raise churn risk, though less strongly.

These agree with the Chi-Square and ANOVA results in notebooks 04 and 05, now measured together in one model.

## Random Forest

- **Settings:** `n_estimators=300`, `min_samples_leaf=5`, `class_weight="balanced"`, `random_state=42`.
- **Outputs in the notebook:** ROC-AUC and classification report on the same test set.
- **Result:** ROC-AUC 0.842, essentially the same as logistic regression. It gives slightly higher precision (0.53 vs 0.51) at the same recall (0.78), but it is harder to explain.

## How to Read the Metrics

| Metric | Meaning here |
|---|---|
| **ROC-AUC** | How well the model ranks churners above non-churners. 0.5 is guessing, 1.0 is perfect |
| **Recall** | Of the customers who really churned, the share the model caught |
| **Precision** | Of the customers the model flagged, the share who really churned |
| **F1** | One score that balances precision and recall |
| **Accuracy** | Share of all predictions that were right. Not reliable here, because "always no churn" already scores about 73.5% |

Recall is the metric that matters most for retention: missing a churner usually costs more than sending an unneeded retention offer. That is why both models use balanced class weights, which raise recall at the cost of some precision.

## Limitations

- The data is a single snapshot from one company, so results may not generalise.
- The models show association, not cause. For example, they do not prove that moving customers to longer contracts would reduce churn.
- Both are baseline models: the numeric features are not scaled, the decision threshold is the default 0.5, and the hyperparameters are not tuned.
- The results come from one train/test split. Cross-validation would show how stable they are.

## How to Run

1. Install the requirements from the repo root: `pip install -r requirements.txt`
2. Make sure `data/telco_cleaned.csv` exists (created by notebook 01, and already included in the repo).
3. Open and run `logistic_regression.ipynb` and `random_forest.ipynb`. Each can be run on its own.

## Libraries Used

| Library | Used for |
|---|---|
| pandas | Loading data, encoding columns |
| scikit-learn | Train/test split, logistic regression, random forest, evaluation metrics |
| matplotlib | Confusion matrix, ROC curve, feature plot |
