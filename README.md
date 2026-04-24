# BNPL Credit Risk — Data Product Analysis

## Problem Statement
BNPL platforms face unsustainable default rates due to inadequate 
risk assessment at onboarding and uniform product policies that do 
not differentiate between high and low risk borrowers.

## Dataset
- 10,345 transactions | 17 variables | 6 countries
- Source: BNPL Credit Risk Dataset(Synthetic Dataset)

## Tools Used
- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook

## Key Findings
1. Entire BNPL customer base is credit-poor (avg score 445 vs 700 benchmark)
2. Credit Score & Risk Score are the only meaningful default predictors
3. Students & Unemployed return only 51 cents per dollar — razor thin margins
4. Uniform installment policy exists across all risk segments — critical gap
5. Fashion + Unemployed combination carries highest default risk at 54%

## Product Recommendations
1. Implement credit-score-based installment caps by segment
2. Strengthen onboarding eligibility using credit & risk score thresholds
3. Apply category-specific purchase limits for high-risk segments
