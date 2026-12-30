# Credit Risk & Interest Rate Analysis

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Statsmodels](https://img.shields.io/badge/Statsmodels-OLS%20%26%20HC3-150458)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Evaluation-F7931E?logo=scikit-learn&logoColor=white)
![License](https://img.shields.io/badge/Status-Complete-2EA44F)

An end-to-end statistical inference, decision analysis, and econometric modeling study examining **credit default risk** and **recorded loan interest rates** on 32,581 loan records (32,416 after exact deduplication), framed around **Vietcombank** as a contextual retail banking case study.

---

## Key Findings at a Glance

- **Deduplication & Baseline Risk:** Removed **165 exact duplicate rows** (`32,581 → 32,416` records). The observed default rate shifted minimally from **21.82%** to **21.87%**.
- **Loan-to-Income Drives Default Risk:** Default rate rises sharply with the loan-to-income band — **13.56%** (`≤ 20%`), **22.02%** (`20–30%`), and **70.44%** (`> 30%`).
- **Interest Rate Stratification:** Only **2.87%** of rate-recorded loans carry rates `> 17%`, yet they account for **8.86%** of all defaults (default rate **67.90%** vs. **12.13%** for rates `≤ 11%`).
- **Decision Analysis (EMV vs. Risk-Averse CE):**
  - `≤ 20%` loan-to-income: **Secured loan** maximizes both EMV (`662.04`) and certainty equivalent (`171.49`).
  - `20–30%` loan-to-income: **Secured loan** maximizes EMV (`887.19`), while risk-averse CARA utility prefers **Reject** (`CE = -20.00`).
  - `> 30%` loan-to-income: **Reject** is optimal under both EMV and CE.
- **Hypothesis Testing:** **9 of 10** planned comparisons are rejected at the 5% significance level after Holm family-wise error adjustment.
- **Interest Rate Modeling (OLS, HC3):** On the held-out test set (`n = 5,701`), `loan_grade` alone explains nearly all predictive signal — adding borrower covariates yields only a modest gain (`R²: 0.9032 → 0.9035`).

---

## Regression Benchmark (Held-Out Test Set, `n = 5,701`)

| Model | `n_train` | `n_test` | Test `R²` | Test `RMSE` | Test `MAE` |
|---|---:|---:|---:|---:|---:|
| **Full OLS (`M0`, with `loan_grade`)** | 22,800 | 5,701 | **0.9035** | **1.0003** | **0.7851** |
| **Grade-Only OLS** | 22,800 | 5,701 | 0.9032 | 1.0023 | 0.7872 |
| **Without `loan_grade`** | 22,800 | 5,701 | 0.3037 | 2.6876 | 2.1671 |
| **Train-Mean Baseline** | 22,800 | 5,701 | -0.0004 | 3.2215 | 2.6900 |

> **Diagnostics note:** Classical homoscedasticity and normality assumptions are rejected at `α = 0.05` (`Koenker–BP`, `White`, `RESET`, `Jarque–Bera`), so inference uses **HC3 heteroscedasticity-robust standard errors** alongside influence checks (`leverage`, `Cook's D`) and quadratic sensitivity models (`F = 9.72`, `p = 7.47 × 10⁻⁸`).

---

## Methodology Pipeline

```mermaid
flowchart LR
    A["Raw Dataset<br/>32,581 × 12"] --> B["Deduplication & EDA<br/>32,416 rows"]
    B --> C["Probability &<br/>Distributions"]
    C --> D["Decision Analysis<br/>EMV · CARA · CE"]
    B --> E["Sampling & FPC<br/>n = 1,034"]
    E --> F["CIs & Hypothesis<br/>Testing (Holm)"]
    B --> G["OLS Regression<br/>HC3 & Diagnostics"]
```

### Notebook Sections

| Section | Focus | Methods & Tools |
|---|---|---|
| **1. Business Context** | Vietcombank credit framing & risk tier segmentation | Loan-to-income & recorded rate band profiling |
| **2. Exploratory Data Analysis** | Cleaning, missingness, distributions & associations | Deduplication, log transforms, Pearson, Spearman, Cramér's V |
| **3. Probability & Distributions** | Default probabilities & rare-event modeling | Bernoulli, Binomial, Hypergeometric, Monte Carlo simulation |
| **4. Decision Under Uncertainty** | Comparing 5 lending actions across risk segments | Decision trees, EMV, CARA utility, CE, LGD sensitivity |
| **5. Sampling & Distributions** | Finite-population sampling design & error | SRSWOR, FPC (`n = 1,034` for 3 pp MOE at 95%), simulation vs. theory |
| **6. CIs & Hypothesis Testing** | Group comparisons & effect sizes | Welch, Mann–Whitney, Newcombe, Hypergeometric, Holm correction |
| **7. Multiple Regression (OLS)** | Modeling `loan_int_rate` & model ablation | HC3 SE, VIF, BP/White, RESET, Cook's D, train/test evaluation |

---

## Repository Structure

```text
credit-risk-interest-rate-analysis/
├── code.ipynb      # Complete reproducible analysis notebook (Sections 1–7)
├── dataset.csv     # Credit Risk Dataset (32,581 records, 12 variables)
├── .gitignore
└── README.md
```

---

## Getting Started

### Prerequisites

- Python 3.9+
- Core libraries: `numpy`, `pandas`, `matplotlib`, `scipy`, `statsmodels`, `scikit-learn`

### Run Locally

```bash
git clone https://github.com/bananacat12/credit-risk-interest-rate-analysis.git
cd credit-risk-interest-rate-analysis

pip install numpy pandas matplotlib scipy statsmodels scikit-learn jupyter
jupyter notebook code.ipynb
```

---

## Data Source & Notes

- Dataset: Credit Risk Dataset (`dataset.csv`, 32,581 records, 12 features; SHA-256 `ce3c6d21...5ff6aac8`).
- Vietcombank is used strictly as a contextual banking case study; the dataset itself is simulated/public credit data and is not proprietary bank data.
- Running `code.ipynb` saves generated tables and figures to `da_final_outputs/`.
