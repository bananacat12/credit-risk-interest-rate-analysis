# Credit Risk & Interest Rate Analysis

Statistical and decision analysis of credit risk and recorded loan interest rates using the Credit Risk Dataset (with Vietcombank as a contextual case study).

## Overview

This repository contains the end-to-end analysis notebook and dataset covering:

1. **Business Context & Problem Framing** — Credit risk profiling and interest rate analysis by risk tier and rate band.
2. **Exploratory Data Analysis (EDA)** — Data cleaning, deduplication, distributions, outliers, missingness, and variable relationships (Pearson, Spearman, Cramér's V).
3. **Probability & Distributions** — Empirical probabilities and Bernoulli, Binomial, and Hypergeometric models of default events.
4. **Decision Analysis Under Uncertainty** — Decision tree comparison using Expected Monetary Value (EMV), CARA utility, certainty equivalent (CE), and LGD / risk-tolerance sensitivity analysis.
5. **Sampling & Sampling Distributions** — Simple random sampling without replacement, theoretical vs. simulated standard errors, and sample size estimation.
6. **Confidence Intervals & Hypothesis Testing** — Design-based confidence intervals, Welch, Mann–Whitney, Newcombe, and Hypergeometric comparisons with Holm adjustment.
7. **Multiple Linear Regression (OLS)** — Modeling recorded loan interest rates with classical vs. HC3 robust standard errors, VIF, Breusch–Pagan/White, RESET diagnostics, Cook's distance, influence/sensitivity checks, and out-of-sample test evaluation.

## Repository Structure

```text
.
├── code.ipynb      # Complete analysis notebook (Sections 1–7)
├── dataset.csv     # Credit Risk Dataset (32,581 records, 12 variables)
├── .gitignore
└── README.md
```

## Usage

Open and run `code.ipynb` in Jupyter Notebook or VS Code with Python 3 and standard scientific libraries (`numpy`, `pandas`, `matplotlib`, `seaborn`, `scipy`, `statsmodels`).
