# Methodology

## Step 1 — Data Collection
Downloaded World GDP dataset from Kaggle. Obtained global
petrol price data from Our World in Data. Both cover 1980–2024.

## Step 2 — Data Cleaning
- Removed duplicate rows
- Standardised country name formats
- Handled missing values (forward fill for minor gaps)
- Aligned date formats across both datasets

## Step 3 — Merging
Merged both datasets on country + year as the shared key.
Result: one clean master dataset with 8,955 observations.

## Step 4 — Exploratory Analysis
Analysed distributions and time trends for both variables.
Visualised regional patterns and identified outliers.

## Step 5 — Correlation Testing
Ran Spearman rank correlation globally and by region.
Used p-values to determine statistical significance.

## Step 6 — Machine Learning
Trained four models using petrol price, consumption,
lagged values, and year as features. Evaluated with
5-fold cross-validation (R² and RMSE).

## Step 7 — AI-Assisted Insight Generation
Used Claude AI with structured prompts to interpret findings
and generate policy-relevant conclusions. All prompts
documented in prompts/prompt_log.md.