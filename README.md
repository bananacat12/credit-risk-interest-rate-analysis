# Credit Risk & Interest Rate Analysis

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)

Statistical inference, decision analysis under uncertainty, and OLS econometric modeling of **credit default risk** and **recorded loan interest rates** (`32,581` raw records, `32,416` after exact deduplication), framed around **Vietcombank** as a contextual retail banking case study.

> **TL;DR:** Loan-to-income strongly separates default risk (`13.56%` → `70.44%`). In interest rate modeling, **`loan_grade` alone explains nearly all predictive signal** (`R² = 0.9032` vs. `0.9035` full model vs. `0.3037` without grade), highlighting why grade assignment must be evaluated carefully for target/pricing leakage before deployment.

---

## Visual Summary

### OLS Test Predictions & Residuals (`n = 5,701`)

![OLS Test Evaluation](assets/ols_test_evaluation.png)

*Observed vs. predicted recorded interest rates cluster into distinct horizontal bands corresponding to credit grades (`A–G`), explaining why `loan_grade` dominates variance explanation.*

### Feature Correlations (Pearson vs. Spearman)

![EDA Correlation Matrices](assets/eda_relationships.png)

---

## Key Results

### Regression Ablation (Held-Out Test Set, `n = 5,701`)

| Model | `n_train` | `n_test` | Test `R²` | Test `RMSE` | Test `MAE` |
|---|---:|---:|---:|---:|---:|
| **Full OLS (`M0`, with `loan_grade`)** | 22,800 | 5,701 | **0.9035** | **1.0003** | **0.7851** |
| **Grade-Only OLS** | 22,800 | 5,701 | 0.9032 | 1.0023 | 0.7872 |
| **Without `loan_grade`** | 22,800 | 5,701 | 0.3037 | 2.6876 | 2.1671 |
| **Train-Mean Baseline** | 22,800 | 5,701 | -0.0004 | 3.2215 | 2.6900 |

### Core Analytical Highlights

- **Data Hygiene:** Removed **165 exact duplicate rows** (`32,581 → 32,416`); default rate shifted minimally (`21.82% → 21.87%`).
- **Default Risk by Loan-to-Income:** `≤ 20%`: **13.56%** · `20–30%`: **22.02%** · `> 30%`: **70.44%**.
- **Default Risk by Recorded Rate Band:** Loans above `17%` make up only **2.87%** of rate-recorded loans yet represent **8.86%** of all defaults (**67.90%** default rate vs. **12.13%** for `≤ 11%`).
- **Decision Analysis (EMV vs. CARA Risk-Averse CE):**
  - `≤ 20%`: **Secured loan** wins under both EMV (`662.04`) and CE (`171.49`).
  - `20–30%`: **Secured loan** maximizes EMV (`887.19`), whereas risk-averse CARA utility selects **Reject** (`CE = -20.00`).
  - `> 30%`: **Reject** dominates under both criteria.
- **Hypothesis Testing:** **9 of 10** planned comparisons rejected at `α = 0.05` after Holm correction.
- **Diagnostics:** Homoscedasticity and normality are rejected (`Koenker–BP`, `White`, `RESET`, `Jarque–Bera`), so inference reports **HC3 robust standard errors**, `Cook's D` influence checks, and quadratic sensitivity tests (`F = 9.72`, `p = 7.47 × 10⁻⁸`).

![Decision Tree Comparison (20–30% Segment)](assets/decision_comparison.png)

---

## Limitations & Practical Implications

1. **Potential pricing leakage with `loan_grade`:** Because `grade_only` nearly matches the full OLS model (`R² = 0.9032` vs. `0.9035`) and removing it drops `R²` to `0.3037`, the model mostly recovers the lender's internal grade-to-rate schedule rather than independent borrower risk. For underwriting new applicants where `loan_grade` is not yet assigned, a separate risk-scoring stage is required.
2. **Contextual case study vs. data source:** Vietcombank serves strictly as a business framing; `dataset.csv` is the public/simulated Credit Risk Dataset (SHA-256 `ce3c6d21...5ff6aac8`), not proprietary bank data.
3. **Notebook language:** Analysis prose and chart labels inside the notebook are currently written in Vietnamese.

---

## Repository Structure

```text
credit-risk-interest-rate-analysis/
├── credit_risk_analysis.ipynb   # Full reproducible analysis (Sections 1–7)
├── dataset.csv                  # Credit Risk Dataset (32,581 × 12)
├── requirements.txt             # Python dependencies
├── assets/                      # Exported figures used in this README
└── README.md
```

---

## Reproduce Locally

```bash
git clone https://github.com/bananacat12/credit-risk-interest-rate-analysis.git
cd credit-risk-interest-rate-analysis

pip install -r requirements.txt
jupyter notebook credit_risk_analysis.ipynb
```

Running the notebook outputs generated tables and figures to `da_final_outputs/`.
