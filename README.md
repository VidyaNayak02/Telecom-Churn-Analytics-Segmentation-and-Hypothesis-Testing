

# Telecom Churn Analytics: Segmentation, Hypothesis Testing and Prediction

Which customers leave a telecom company, and are the differences between customer groups real or just random? This project cleans the IBM Telco dataset, explores it with 13 plots, segments customers by tenure, tests what is associated with churn using Chi-Square and one-way ANOVA (the Chi-Square tests are also worked out by hand and cross-checked against SciPy), and trains two models to predict churn.

## Problem Statement

Winning a new customer usually costs more than keeping an existing one, so understanding churn is worth money. This project asks:

- Which customer characteristics are associated with churn?
- Do customer groups differ in a statistically significant way, and how large are the differences?
- How well can churn be predicted?

## Key Findings

About 26.5% of the 7,043 customers churned. Findings 1 to 4 and 6 to 8 are statistically significant (p < 0.001); finding 5 is descriptive.

| # | Finding | Numbers |
|---|---|---|
| 1 | Contract type is the factor most strongly associated with churn | Month-to-month 42.7%, one year 11.3%, two year 2.8% (Cramér's V = 0.41) |
| 2 | New customers are the most likely to leave | Churn falls from 45.6% (0 to 16 months) to 7.3% (58 to 72 months) |
| 3 | Fiber optic customers churn far more | Fiber 41.9%, DSL 19.0%, no internet 7.4% |
| 4 | Electronic check users churn the most | Electronic check 45.3%, mailed check 19.1%, bank transfer 16.7%, credit card 15.2% |
| 5 | Churned customers are newer and pay more | Median tenure about 10 vs 38 months, median monthly charge about $80 vs $64 |
| 6 | Internet service accounts for most of the variation in monthly charges | Fiber about $92, DSL about $58, no internet about $21 (η² = 0.82) |
| 7 | Longer contracts go with longer stays | Average tenure 18, 42 and 57 months (η² = 0.46) |
| 8 | Tenure segment has only a small effect on monthly charges | η² = 0.056: a tiny p-value does not always mean an important difference |
| 9 | Churn can be predicted fairly well | Logistic regression: ROC-AUC 0.84, catches 78% of churners |

## Dataset

IBM Telco Customer Churn: 7,043 customers and 21 columns (demographics, account details, services, charges, churn label). Two columns were added: `Churn_flag` (1 = churned) and a tenure segment.

**Cleaning:** `TotalCharges` was converted from text to numeric, and its 11 blank values (customers with tenure 0, not yet billed) were set to 0. Text columns were stripped of whitespace, `SeniorCitizen` was mapped to Yes/No, and no duplicates were found.

## Repository Structure

```
Telecom Churn Analytics/
├── README.md
├── requirements.txt
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.csv   raw data
│   ├── telco_cleaned.csv                      after preprocessing
│   └── telco_segmented.csv                    cleaned + tenure segment
├── notebooks/
│   ├── 01_preprocessing.ipynb                 clean data, create Churn_flag
│   ├── 02_eda.ipynb                           13 plots
│   ├── 03_segmentation.ipynb                  K-Means on tenure
│   ├── 04_chi_square.ipynb                    4 Chi-Square tests with Cramér's V
│   └── 05_anova.ipynb                         3 ANOVA tests with η², Tukey HSD, Levene
├── model/
│   ├── README.md
│   ├── Logistic_regression.ipynb              main prediction model
│   └── random_forest.ipynb                    comparison model
├── images/                                    all saved plots
└── handwritten_cross_check/                   hand calculations (scanned)
```

## Methodology

1. **Preprocess:** check types, nulls and duplicates, fix `TotalCharges`, create the churn flag.
2. **Explore:** univariate, bivariate and correlation analysis, then churn rate by group.
3. **Segment:** group customers by tenure with K-Means.
4. **Test hypotheses:** Chi-Square (categorical vs churn) and one-way ANOVA (numeric across groups), α = 0.05.
5. **Measure effect size:** Cramér's V and η², because with 7,043 customers even small differences become significant.
6. **Cross-check by hand:** the four Chi-Square tests, compared with SciPy.
7. **Predict:** logistic regression and random forest on an 80/20 stratified split, evaluated with ROC-AUC, recall, precision and F1.

## Segmentation

K-Means on tenure, with k chosen using the elbow method and silhouette score. The silhouette score is highest at k = 2 (0.68), but k = 4 (0.63) was chosen to get four business-friendly segments.

| Segment | Tenure (months) | Customers | Churn rate |
|---|---|---|---|
| 0 (new) | 0 to 16 | 2,550 | 45.6% |
| 1 | 17 to 37 | 1,557 | 23.2% |
| 2 | 38 to 57 | 1,326 | 17.0% |
| 3 (loyal) | 58 to 72 | 1,610 | 7.3% |

## Hypothesis Testing Results

**Chi-Square tests (churn vs category).** All reject H₀ (p < 0.001). Every expected cell count is above 5.

| Variable | χ² | dof | Cramér's V | Strength |
|---|---|---|---|---|
| Contract | 1184.60 | 2 | 0.410 | Moderate to strong |
| Tenure segment | 853.29 | 3 | 0.348 | Moderate |
| Internet service | 732.31 | 2 | 0.322 | Moderate |
| Payment method | 648.14 | 3 | 0.303 | Moderate |

**One-way ANOVA.** All reject H₀ (p < 0.001), and Tukey HSD shows every pair of groups differs.

| Test | F | η² | Effect |
|---|---|---|---|
| Monthly charges by internet service | 16111.65 | 0.821 | Very large |
| Tenure by contract type | 2960.02 | 0.457 | Large |
| Monthly charges by tenure segment | 140.51 | 0.056 | Small |

Levene's test was significant in all three ANOVAs, so group variances are not equal. The groups are large and the differences big, so the conclusions hold, but this is listed as a limitation.

## Handwritten Cross-Check

All four Chi-Square tests were also calculated by hand (expected counts, χ², degrees of freedom, critical value, Cramér's V). The scans are in `handwritten_cross_check/`. The results match SciPy.

| Test | χ² by hand | χ² SciPy | V by hand | V SciPy |
|---|---|---|---|---|
| Tenure segment | 853.30 | 853.29 | 0.348 | 0.348 |
| Internet service | 732.28 | 732.31 | 0.322 | 0.322 |
| Contract | 1184.58 | 1184.60 | 0.410 | 0.410 |
| Payment method | 648.15 | 648.14 | 0.303 | 0.303 |

## Predictive Models

Two models were trained to predict churn and compared on the same test set (1,409 customers, 374 of whom churned). Details are in [`model/README.md`](model/README.md).

| Metric (churners) | Logistic Regression | Random Forest |
|---|---|---|
| ROC-AUC | 0.839 | 0.842 |
| Recall | 0.78 | 0.78 |
| Precision | 0.51 | 0.53 |
| F1 | 0.61 | 0.63 |

- Both catch about 78% of churners and clearly beat a model that always predicts "no churn" (ROC-AUC 0.50).
- The two perform almost the same, so **logistic regression is kept as the main model** because it is easier to explain.
- In the logistic regression, **fiber optic internet** raises churn risk the most, and **two-year and one-year contracts** lower it the most. This agrees with the Chi-Square results, now measured with the other features held fixed.

## Visual Highlights

All 15 figures are in the `images/` folder.

| ![Churn rate by contract](images/12_churn_rate_contract.png) | ![Churn rate by payment method](images/13_churn_rate_payment.png) |
| Churn rate by contract type | Churn rate by payment method |
| ![Tenure vs monthly charges](images/07_scatter_tenure_monthlycharges.png) | ![Churn by tenure](images/11_line_churn_by_tenure.png) |
| Churned customers cluster at short tenure | Churn rate falls as tenure rises |

## Business Recommendations

These show association, not proven cause, so they are best tested with a small pilot.

1. **Move month-to-month customers to longer contracts.** Churn drops from 43% to 11% (one year) and 3% (two year).
2. **Focus on the first 16 months.** Nearly half of the newest segment churns, so onboarding calls and early offers would reach the highest-risk group.
3. **Investigate fiber optic.** Fiber customers pay the most (about $92) and churn at 42%. Check price, service quality and competition.
4. **Encourage automatic payment.** Electronic check users churn at 45%, against 15 to 17% for automatic payment.

## Limitations

- The data is a single snapshot from one company, so findings may not generalise.
- The tests and models show association, not causation.
- ANOVA's equal-variance assumption is not met (Levene's test), though the effects are large and the groups big.
- The tenure segments come from K-Means on one variable, which behaves much like binning. The silhouette score favours k = 2, and k = 4 was chosen for interpretability.
- The prediction models are baselines: numeric features are not scaled, the threshold is the default 0.5, and results come from one train/test split. Precision is about 0.5, so about half of the customers flagged as likely to churn will not churn.

## How to Run

```
git clone https://github.com/VidyaNayak02/Telecom-Churn-Analytics-Segmentation-and-Hypothesis-Testing
cd Telecom-Churn-Analytics-Segmentation-and-Hypothesis-Testing
pip install -r requirements.txt
jupyter notebook
```

Run notebooks 01 to 05 in order. Notebook 01 creates `data/telco_cleaned.csv` and notebook 03 creates `data/telco_segmented.csv`; both are already in the repo, so any notebook can also be run on its own. The two models in `model/` need only `data/telco_cleaned.csv`.

## Libraries Used

| Library | Used for |
|---|---|
| pandas, numpy | Data handling and calculations |
| matplotlib, seaborn | Plots |
| scipy | Chi-Square, ANOVA, Levene tests |
| statsmodels | Tukey HSD post-hoc test |
| scikit-learn | K-Means, silhouette score, logistic regression, random forest, evaluation metrics |

## Source

IBM Sample Data Sets, Telco Customer Churn (also available on Kaggle).

## Author

**Vidya Nayak**, B.Tech Computer Science and Engineering, MIT Manipal
Completed as coursework for a Data Analytics course.
