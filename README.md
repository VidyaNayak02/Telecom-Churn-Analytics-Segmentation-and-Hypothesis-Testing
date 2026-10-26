# Telecom Churn Analytics: Segmentation and Hypothesis Testing

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange)
![Tests](https://img.shields.io/badge/Tests-Chi--Square%20%7C%20ANOVA-purple)
![Dataset](https://img.shields.io/badge/Dataset-IBM%20Telco%20Churn-green)

Which customers leave a telecom company, and is the difference between customer groups real or just random? This project cleans the IBM Telco dataset, explores it with 13 plots, segments customers by tenure, and tests what drives churn with **Chi-Square** and **one-way ANOVA**. The four chi-square tests are also calculated by hand and cross-checked against SciPy..

## Table of Contents

1. [Problem Statement](#problem-statement)
2. [Key Findings](#key-findings)
3. [Dataset](#dataset)
4. [Repository Structure](#repository-structure)
5. [Methodology](#methodology)
6. [Segmentation](#segmentation)
7. [Hypothesis Testing Results](#hypothesis-testing-results)
8. [Handwritten Cross-Check](#handwritten-cross-check)
9. [Visual Highlights](#visual-highlights)
10. [Business Recommendations](#business-recommendations)
11. [Limitations](#limitations)
12. [How to Run](#how-to-run)
13. [Libraries Used](#libraries-used)
14. [Source](#source)

## Problem Statement

Winning a new customer usually costs more than keeping an existing one, so understanding churn is worth money. This project asks:

- Which customer characteristics are associated with churn?
- Do customer groups (contract type, internet service, payment method, tenure segment) differ in a way that is **statistically significant**?
- How **large** are those differences, not just whether they exist?

## Key Findings

About **26.5%** of the 7,043 customers churned. The patterns below are all statistically significant (p < 0.001).

| # | Finding | Numbers |
|---|---|---|
| 1 | **Contract type is the strongest driver of churn** | Month-to-month 42.7%, one year 11.3%, two year 2.8% (Cramér's V = 0.41) |
| 2 | **New customers are the most likely to leave** | Churn falls from 45.6% in the newest tenure segment (0 to 16 months) to 7.3% in the longest (58 to 72 months) |
| 3 | **Fiber optic customers churn far more than others** | Fiber 41.9%, DSL 19.0%, no internet 7.4% |
| 4 | **Electronic check users churn the most** | Electronic check 45.3%, mailed check 19.1%, bank transfer 16.7%, credit card 15.2% |
| 5 | **Churned customers are newer and pay more** | Median tenure about 10 vs 38 months, median monthly charge about  $80 vs $64 |
| 6 | **Internet service almost fully explains monthly charges** | Fiber about $92, DSL about $58, no internet about $21 (η² = 0.82) |
| 7 | **Longer contracts mean longer stays** | Average tenure 18, 42 and 57 months for month-to-month, one-year and two-year (η² = 0.46) |
| 8 | **Tenure segment has only a small effect on monthly charges** | η² = 0.056, so a very small p-value does not always mean an important difference |

## Dataset

**IBM Telco Customer Churn** (`WA_Fn-UseC_-Telco-Customer-Churn`): 7,043 customers and 21 columns covering demographics, account information, subscribed services, charges and a churn label.

| Group | Columns |
|---|---|
| Demographics | gender, SeniorCitizen, Partner, Dependents |
| Account | tenure, Contract, PaperlessBilling, PaymentMethod |
| Services | PhoneService, MultipleLines, InternetService, OnlineSecurity, OnlineBackup, DeviceProtection, TechSupport, StreamingTV, StreamingMovies |
| Charges | MonthlyCharges, TotalCharges |
| Target | Churn (Yes/No) |

**Columns added in this project:** `Churn_flag` (1 = churned, 0 = retained) and `tenure_cluster` (0 to 3).

**Cleaning steps**
- `TotalCharges` was stored as text. It was converted to numeric, which exposed 11 blank values (all customers with `tenure = 0`).
- Those 11 values were filled with 0, because these customers have just joined and have not been billed yet.
- Whitespace was stripped from text columns, and `SeniorCitizen` was mapped from 0/1 to No/Yes.
- No duplicate rows or duplicate customer IDs were found.

## Repository Structure

```
Telecom Churn Analytics: Segmentation and Hypothesis Testing/
├── README.md
├── requirements.txt
├── data/
│   ├── WA_Fn-UseC_-Telco-Customer-Churn.xls    raw data (CSV format)
│   ├── telco_cleaned.csv                       after preprocessing
│   └── telco_segmented.csv                     cleaned + tenure_cluster
├── notebooks/
│   ├── 01_preprocessing.ipynb
│   ├── 02_eda.ipynb
│   ├── 03_segmentation.ipynb
│   ├── 04_chi_square.ipynb
│   └── 05_anova.ipynb
├── images/                                      all saved plots
└── handwritten_cross_check/                     hand calculations (scanned)
```

| Notebook | What it does | Reads | Writes |
|---|---|---|---|
| `01_preprocessing` | Loads, checks and cleans the data, creates `Churn_flag` | raw data | `telco_cleaned.csv` |
| `02_eda` | 13 plots: distributions, comparisons, correlation, churn rates | `telco_cleaned.csv` | `images/` |
| `03_segmentation` | K-Means on tenure, elbow and silhouette, churn by segment | `telco_cleaned.csv` | `telco_segmented.csv` |
| `04_chi_square` | 4 chi-square tests of independence with Cramér's V | `telco_segmented.csv` | none |
| `05_anova` | 3 one-way ANOVA tests with η², Tukey HSD and Levene | `telco_segmented.csv` | none |

Run the notebooks in order. Notebooks 02, 04 and 05 do not change the data files.

## Methodology

1. **Preprocess:** check shape, types, nulls and duplicates, fix `TotalCharges`, standardise labels, create the churn flag.
2. **Explore (EDA):** univariate, bivariate and correlation analysis, then churn rate by group.
3. **Segment:** group customers by tenure with K-Means (see below).
4. **Test hypotheses:** Chi-Square for two categorical variables, ANOVA for a numeric variable across 3 or more groups. Significance level α = 0.05.
5. **Measure effect size:** Cramér's V for chi-square, η² for ANOVA. With 7,043 customers even small differences become significant, so effect size shows what actually matters.
6. **Cross-check by hand:** all four chi-square tests are worked out on paper from the formula and compared with SciPy..

Categorical variables are used with their original labels, so no encoding was needed for these tests.

## Segmentation

Customers were grouped by **tenure** using K-Means (scikit-learn). The number of clusters was compared using the elbow method and silhouette score. The silhouette score is highest at k = 2 (0.68), but **k = 4 (0.63)** was chosen to get four segments that are useful for business analysis. Clusters were re-ordered so that 0 is the newest group and 3 is the longest-tenure group.

| Segment | Tenure range (months) | Customers | Churn rate |
|---|---|---|---|
| 0 (new) | 0 to 16 | 2,550 | 45.6% |
| 1 | 17 to 37 | 1,557 | 23.2% |
| 2 | 38 to 57 | 1,326 | 17.0% |
| 3 (loyal) | 58 to 72 | 1,610 | 7.3% |

## Hypothesis Testing Results

### Chi-Square test of independence (churn vs category)

H₀: churn is independent of the variable. H₁: churn depends on the variable.

| Variable | χ² | dof | p-value | Cramér's V | Strength | Decision |
|---|---|---|---|---|---|---|
| Contract | 1184.60 | 2 | < 0.001 | 0.410 | Moderate to strong | Reject H₀ |
| Tenure segment | 853.29 | 3 | < 0.001 | 0.348 | Moderate | Reject H₀ |
| Internet service | 732.31 | 2 | < 0.001 | 0.322 | Moderate | Reject H₀ |
| Payment method | 648.14 | 3 | < 0.001 | 0.303 | Moderate | Reject H₀ |

All expected cell counts are above 5 (smallest about 352), so the chi-square assumption holds.

### One-way ANOVA (numeric variable across groups)

H₀: the group means are equal. H₁: at least one group mean is different. Tukey HSD shows which pairs differ.

| Test | Groups | F | p-value | η² | Effect | Tukey HSD |
|---|---|---|---|---|---|---|
| Monthly charges by internet service | DSL, Fiber, No | 16111.65 | < 0.001 | 0.821 | Very large | All pairs differ |
| Tenure by contract type | Month-to-month, 1 year, 2 year | 2960.02 | < 0.001 | 0.457 | Large | All pairs differ |
| Monthly charges by tenure segment | 4 segments | 140.51 | < 0.001 | 0.056 | Small | All pairs differ |

**Assumption note:** Levene's test was significant in all three ANOVA tests, so group variances are not equal (for example, the "no internet" group has a standard deviation of $2.16 against $16.26 for DSL). The groups are large and the differences are big, so the conclusions are not affected, but this is stated openly as a limitation.

### Formulas used

$$E_{ij} = \frac{(\text{row total}_i)(\text{column total}_j)}{N} \qquad \chi^2 = \sum \frac{(O_{ij} - E_{ij})^2}{E_{ij}} \qquad df = (r-1)(c-1)$$

$$\text{Cramér's } V = \sqrt{\frac{\chi^2}{N \cdot \min(r-1,\ c-1)}}$$

$$F = \frac{SSB/(k-1)}{SSW/(N-k)} \qquad \eta^2 = \frac{SSB}{SSB + SSW}$$

The folder `handwritten_cross_check/` holds scanned handwritten calculations for **all four chi-square tests** (tenure segment, internet service, contract and payment method). For each test the steps are:

1. Build the observed table (group × churn) with row and column totals.
2. Expected count for each cell = (row total × column total) / N.
3. χ² = Σ (O − E)² / E, with df = (rows − 1)(columns − 1).
4. Compare χ² with the critical value at α = 0.05 (5.991 for df = 2, 7.815 for df = 3), then decide.
5. Cramér's V = √(χ² / (N × 1)), since every table has 2 columns.
6. Compare with the SciPy result.

| Test | df | χ² by hand | χ² SciPy | V by hand | V SciPy |
|---|---|---|---|---|---|
| Tenure segment | 3 | 853.30 | 853.29 | 0.348 | 0.348 |
| Internet service | 2 | 732.28| 732.31 | 0.322 | 0.322 |
| Contract | 2 | 1184.58 | 1184.60 | 0.410| 0.410 |
| Payment method | 3 | 648.15 | 648.14 | 0.303 | 0.303 |

None of these tables is 2 × 2, so SciPy applies no continuity correction and the hand results should match the code.

## Visual Highlights

| | |
|---|---|
| ![Churn rate by contract](images/12_churn_rate_contract.png) | ![Churn rate by payment method](images/13_churn_rate_payment.png) |
| Churn rate by contract type | Churn rate by payment method |
| ![Tenure vs monthly charges](images/07_scatter_tenure_monthlycharges.png) | ![Churn by tenure](images/11_line_churn_by_tenure.png) |
| Churned customers cluster at short tenure | Churn rate falls as tenure rises |
| ![Boxplot tenure](images/06_boxplot_tenure.png) | ![Correlation heatmap](images/09_correlation_heatmap.png) |
| Tenure by churn | Correlation: tenure, total charges, churn |
| ![Elbow plot](images/14_elbow_plot.png) | ![Churn by tenure segment](images/15_churn_by_tenure_cluster.png) |
| Elbow method for K-Means | Churn rate by tenure segment |

All 15 figures are in the `images/` folder.

## Business Recommendations

These follow from the results above. They show association, not proven cause, so they are best tested with a small pilot.

1. **Move month-to-month customers to longer contracts.** Churn drops from 43% to 11% (one year) and 3% (two year). An annual-contract discount is the most direct lever.
2. **Focus on the first 16 months.** Nearly half of the newest segment churns. Onboarding calls, early-life offers and check-ins would reach the highest-risk group.
3. **Investigate fiber optic.** Fiber customers pay the most (about $92) and churn at 42%. Check price, service quality and competition in that segment.
4. **Encourage automatic payment.** Electronic check users churn at 45%, against 15 to 17% for automatic payment. A small incentive to switch to bank transfer or card may help.

## Limitations 

- The data is a **single snapshot** from one company, so findings may not generalise.
- The tests show **association, not causation**.
- ANOVA's equal-variance assumption is not met (Levene's test), though the effects are large and the groups big.
- The tenure segments come from K-Means on one variable, which behaves much like binning. The silhouette score favours k = 2, and k = 4 was chosen for interpretability.


## How to Run

```bash
git clone https://github.com/VidyaNayak02/Telecom-Churn-Analytics-Segmentation-and-Hypothesis-Testing
cd Telecom-Churn-Analytics-Segmentation-and-Hypothesis-Testing
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in the order `01` to `05`. Notebook 01 creates `data/telco_cleaned.csv` and notebook 03 creates `data/telco_segmented.csv`. Both are already included in the repo, so any notebook can also be run on its own.

## Libraries Used

| Library | Used for |
|---|---|
| pandas, numpy | data handling and calculations |
| matplotlib, seaborn | plots |
| scipy | chi-square, ANOVA, Levene tests |
| statsmodels | Tukey HSD post-hoc test |
| scikit-learn | K-Means and silhouette score |

## Source

IBM Sample Data Sets, Telco Customer Churn (also available on Kaggle).

## Author
Vidya Nayak
BTech Computer Science and Engineering
MIT Manipal

## Under the Guidance of
Dr Arul Elango G
Assistant Professor -Senior Scale
MIT Manipal

This project was completed as coursework for a Data Analytics course, applying exploratory data analysis, customer segmentation and hypothesis testing (Chi-Square and ANOVA) to the IBM Telco Customer Churn dataset.
