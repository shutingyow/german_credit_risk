# German Credit Risk — Default Prediction Model

A machine learning project predicting consumer loan defaults using the German Credit dataset (1,000 borrowers).

> Built by a former corporate banking relationship manager — combining credit domain expertise with machine learning to identify non-obvious risk signals in consumer lending data.

## Executive Summary
By deploying an optimised XGBoost credit model, the bank can reduce total credit losses by 21,263 DM per 200 loans — a 50% improvement over the current baseline — while maintaining a sustainable false alarm rate. Extrapolated to a 10,000 borrower portfolio, this represents approximately 1,063,159 DM in annual savings.

## Key Findings
- **Checking account status** is the strongest ability-to-pay indicator — negative balances signal 49% default rate vs 12% for borrowers with no checking account
- **Employment stability** drops default risk markedly after 1 year — unemployed and <1 year employed borrowers default at 37-41%
- **'Clean' credit files hide the riskiest borrowers** — borrowers with no credits or all paid have 62% default rate, driven by credit shopping behaviour across multiple institutions

## Models
| Model | Accuracy | Precision | Recall | AUC |
|-------|---------|-----------|--------|-----|
| Random Forest | 78.5% | 76.7% | 39.0% | 0.816 |
| Logistic Regression | 73.0% | 56.8% | 35.6% | 0.731 |
| XGBoost (selected) | 79.0% | 70.7% | 49.2% | 0.809 |
| XGBoost (optimised) | — | 50.0% | 84.7% | — |

## Business Impact
- Optimised threshold reduces missed defaults from 30 to 9 per 200 loans
- Net saving of 21,263 DM per 200 loans (~1M DM extrapolated to 10,000 borrower portfolio)

## Tools
Python, Pandas, Scikit-learn, XGBoost, Plotnine, Matplotlib, StatsModels

## Author
Background in corporate banking credit underwriting, transitioning to fintech product management.
