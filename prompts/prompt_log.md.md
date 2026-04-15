# Prompt Log — Claude AI Analysis

This file documents every prompt used during the analysis,
in the order they were used.

---

## Prompt 1 — Project Setup

"I will provide you with two global datasets:
1. World GDP by country (1980–2024)
2. Global petrol prices (1980–2024)

You are to act as a Senior Data Scientist. Clean both datasets,
handle missing values, and merge them on country and year."

What it produced:
Claude identified missing values, standardised country name
formats, and merged both datasets on a shared country + year key.

---

## Prompt 2 — Exploratory Analysis

"Perform exploratory data analysis on the merged dataset.
Identify distributions, trends, outliers, and any notable
patterns between petrol price and GDP across regions."

What it produced:
Claude surfaced regional differences, identified the 1990s
as an anomaly period, and flagged MENA nations as behaving
differently from the global trend.

---

## Prompt 3 — Correlation Analysis

"Run a Spearman rank correlation between petrol prices and GDP.
Break this down by region. Report correlation coefficients
and p-values. Flag which relationships are statistically
significant."

What it produced:
Spearman r = -0.57 globally (p < 0.001). MENA showed no
significant correlation (r = -0.06, p = 0.73). Sub-Saharan
Africa and South Asia showed the strongest negative correlation.

---

## Prompt 4 — Machine Learning

"Build predictive models to forecast GDP using petrol price
and related features. Use Linear Regression, Ridge, Random
Forest, and Gradient Boosting. Evaluate using 5-fold
cross-validation. Report R² and RMSE."

What it produced:
All models returned negative R², confirming that petrol price
alone cannot reliably predict GDP. Year (time trend) was the
strongest feature at 44% importance.

---

## Prompt 5 — Causal Interpretation

"Based on the analysis, provide an expert interpretation.
Does petrol price drive GDP? What are the confounding factors?
What would you recommend for policy and further research?"

What it produced:
Claude identified shared time trends (China/India growth) as
the main confounder, and recommended energy subsidy policy
over reliance on commodity price movements.