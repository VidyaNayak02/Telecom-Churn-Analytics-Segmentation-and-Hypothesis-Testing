# Churn Prediction Models

Notebooks 01 to 07 in this repo explain **what is associated with churn**. This folder **predicts it**: two models are trained on the cleaned IBM Telco data to find which customers are likely to leave, then compared with stratified cross-validation and checked on a held-out test set.

| Model | Notebook | Role |
|---|---|---|
| Logistic Regression | `Logistic_regression.ipynb` | Main model: simple and explainable |
| Random Forest | `random_forest.ipynb` | Comparison model: checks whether a more complex model does better |
| Both models | `stratified_cross_validation.ipynb` | 5-fold stratified cross-validation to check the scores are stable |

## Results at a Glance

Both models were compared with 5-fold stratified cross-validation on the training set (mean ± standard deviation across the 5 folds). Churners are the positive class.

| Metric | Logistic Regression | Random Forest |
|---|---|---|
| ROC-AUC | 0.845 ± 0.014 | 0.845 ± 0.011 |
| Recall | 0.793 ± 0.037 | 0.742 ± 0.034 |
| Precision | 0.520 ± 0.019 | 0.560 ± 0.016 |
| F1 | 0.628 ± 0.023 | 0.638 ± 0.021 |

Both models were then evaluated once on the held-out test set (1,409 customers, of whom 374 (26.5%) actually churned):

| Test set | Logistic Regression | Random Forest |
|---|---|---|
| ROC-AUC | 0.839 | 0.841 |
| Recall | 0.78 | 0.73 |
| Precision | 0.51 | 0.54 |
| F1 | 0.61 | 0.62 |
| Accuracy | 0.74 | 0.76 |

The test-set scores are in line with the cross-validation scores for both models.

**Takeaway:** the two models are tied on ROC-AUC (about 0.84 for both). Logistic regression catches more churners (higher recall), and random forest raises fewer false alarms (higher precision). Because the more complex model brought no real gain in ROC-AUC, logistic regression is kept as the main model: it is easier to explain, and its coefficients show which features raise or lower churn risk.

**Baseline for comparison:** a model that always predicts "no churn" is about 73.5% accurate but catches no churners (ROC-AUC 0.50). Both models beat this clearly.

## Data and Setup (same for all three notebooks)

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
- **Test-set result:** the model correctly identified 290 of the 374 churners (78% recall). About half of the customers it flags really churn (51% precision), so the rest are false alarms.

**What drives churn in the model** (holding the other features fixed, compared with the reference group):
- **Fiber optic internet** is the strongest feature that raises churn risk, compared with DSL.
- **Two-year and one-year contracts** are the strongest features that lower it, compared with month-to-month.
- Electronic check payment, paperless billing, and streaming services also raise churn risk, though less strongly.

These agree with the Chi-Square and ANOVA results in notebooks 04 to 06, now measured together in one model.

## Random Forest

- **Settings:** `n_estimators=300`, `min_samples_leaf=5`, `class_weight="balanced"`, `random_state=42`.
- **Outputs in the notebook:** ROC-AUC and classification report on the test set, a confusion matrix, an ROC curve, and a plot of the 10 most important features.
- **Test-set result:** ROC-AUC 0.841, recall 0.73 and precision 0.54. It flags fewer false alarms than logistic regression but catches fewer churners.
- **Cross-validation result:** ROC-AUC 0.845, the same as logistic regression. It has higher precision (0.560 vs 0.520) but lower recall (0.742 vs 0.793), and it is harder to explain.
- **Feature importance** shows how much each feature helps the forest, but not whether it raises or lowers churn.

## Stratified Cross-Validation

A single train/test split can be lucky or unlucky, so both models were also scored with 5-fold stratified cross-validation (`StratifiedKFold`, shuffled, `random_state=42`) on the training set. The test set was not used.

- **Stratified** means every fold keeps the same churn rate: about 26.5% in the full data, and 0.265 in each validation fold.
- **The scores are stable.** The standard deviation of ROC-AUC across folds is about 0.01 for both models.
- **Cross-validation matches the test set.** Logistic regression scores 0.845 in cross-validation and 0.839 on the test set, and random forest scores 0.845 and 0.841, so the results are not an artefact of one split.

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
- Both are untuned baseline models: the numeric features are not scaled, the decision threshold is the default 0.5, and the hyperparameters are not tuned.
- Cross-validation shows the scores are stable, but precision is only about 0.5 to 0.56, so roughly half of the customers flagged as likely to churn will not churn.

## How to Run

1. Install the requirements from the repo root: `pip install -r requirements.txt`
2. Make sure `data/telco_cleaned.csv` exists (created by notebook 01, and already included in the repo).
3. Open and run `Logistic_regression.ipynb`, `random_forest.ipynb` and `stratified_cross_validation.ipynb`. Each can be run on its own.

## Libraries Used

| Library | Used for |
|---|---|
| pandas | Loading data, encoding columns |
| scikit-learn | Train/test split, stratified cross-validation, logistic regression, random forest, evaluation metrics |
| matplotlib | Confusion matrix, ROC curve, feature plots, cross-validation boxplot |
