# Part 1 EDA

This folder contains the Part 1 exploratory data analysis deliverables only. No models are built here.

## Files

- `eda_audit.ipynb`: reproducible EDA notebook that loads all datasets, joins them at customer grain, audits data quality, and creates charts.
- `data_quality_report.md`: written audit of schema, missing values, duplicates, joins, dates, outliers, and leakage risks.
- `business_memo.md`: business-facing summary and churn-risk hypotheses based on dataset outputs.
- `dataset_overview.md`: dataset overview used as local project context.

## Data Sources

The analysis reads the CSV files in `../dataset/`.

## How To Run

Open `eda_audit.ipynb` and run all cells from top to bottom. The notebook uses pandas, numpy, matplotlib, and seaborn.

## Important Rules

- Snapshot date is `2025-09-30`.
- Target window is `2025-10-01` to `2025-11-29`.
- Exclude post-snapshot orders from feature engineering.
- Do not use `churn_next_60d` as a predictor.
- Do not use `split` as a predictor.
- This part is EDA and data audit only; model training belongs in a later part.
