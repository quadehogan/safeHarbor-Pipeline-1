# safeHarbor-Pipeline-1: Donor Churn Prediction

This pipeline builds an early-warning system for Safe Harbor (Lighthouse Sanctuary) that predicts which recurring donors are at risk of lapsing within the next 90 days.

## What it does

- Loads donor and donation history from CSVs
- Engineers features such as recency, frequency, monetary value (RFM), and engagement patterns
- Trains and evaluates multiple classifiers (Logistic Regression, Random Forest, Gradient Boosting) using stratified cross-validation
- Selects the best model based on ROC-AUC and recall for the churn class
- Outputs a scored donor list with per-donor `top_risk_factors` to support targeted outreach

## Success criteria

- ROC-AUC ≥ 0.75 on held-out test set
- Recall (churn class) ≥ 0.70

## Output

A serialized model artifact and a scored CSV listing each donor's churn probability and top risk factors for staff review.

---

> **Warning:** This pipeline will not run without the required CSV data files. It expects the following files to be present in a `./csvs/` directory relative to the notebook:
> - `supporters.csv`
> - `donations.csv`
>
> These files contain private organizational data and are not included in this repository.
