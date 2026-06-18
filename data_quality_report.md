# Part 1 Data Quality Report

Generated from `./dataset/*` and `./Part1_EDA/dataset_overview.md`. Analysis uses snapshot date `2025-09-30` and does not build models.

## Dataset Inventory

| table | rows | columns | primary_key_candidate | unique_primary_key_values | duplicate_primary_key_rows |
| --- | --- | --- | --- | --- | --- |
| customers.csv | 2400 | 9 | customer_id | 2400 | 0 |
| orders.csv | 10009 | 10 | order_id | 10009 | 0 |
| support_tickets.csv | 1921 | 8 | ticket_id | 1921 | 0 |
| web_events_snapshot.csv | 2400 | 10 | customer_id | 2400 | 0 |
| intervention_history.csv | 2400 | 5 | customer_id | 2400 | 0 |
| churn_labels.csv | 2400 | 4 | customer_id | 2400 | 0 |
| rfm_modeling_snapshot.csv | 2400 | 29 | customer_id | 2400 | 0 |

## Missing Values

| table | column | missing_rows | missing_pct |
| --- | --- | --- | --- |
| customers.csv | loyalty_tier | 1386 | 57.75 |
| customers.csv | skin_type | 401 | 16.71 |
| orders.csv | rating | 80 | 0.8 |
| rfm_modeling_snapshot.csv | loyalty_tier | 1386 | 57.75 |

- `customers.csv` has 1,386 missing `loyalty_tier` values and 401 missing `skin_type` values.
- `orders.csv` has 80 missing `rating` values.
- No missing values were found in the other loaded columns.

## Duplicate Analysis

- Primary-key duplicate rows: none across the seven CSV tables.
- `orders.csv` contains 12 duplicate-like order IDs ending in `_DUP`; these are unique `order_id` values but should be reviewed before order-level analysis.

## Join Issues

| table | unique_customer_ids | ids_not_in_customers | customers_missing_from_table |
| --- | --- | --- | --- |
| orders.csv | 2400 | 0 | 0 |
| support_tickets.csv | 1247 | 0 | 1153 |
| web_events_snapshot.csv | 2400 | 0 | 0 |
| intervention_history.csv | 2400 | 0 | 0 |
| churn_labels.csv | 2400 | 0 | 0 |
| rfm_modeling_snapshot.csv | 2400 | 0 | 0 |

- All customer-level snapshot tables cover all 2,400 customers.
- `orders.csv` covers all 2,400 customers.
- `support_tickets.csv` covers 1,247 customers, leaving 1,153 customers without support tickets.
- No table contains `customer_id` values outside `customers.csv`.

## Date Consistency

| dataset | date_column | min_date | max_date | rows_after_snapshot |
| --- | --- | --- | --- | --- |
| customers.csv | signup_date | 2024-01-01 | 2025-09-15 | 0 |
| orders.csv | order_date | 2024-01-09 | 2025-11-29 | 1872 |
| support_tickets.csv | ticket_date | 2024-01-13 | 2025-09-30 | 0 |
| web_events_snapshot.csv | snapshot_date | 2025-09-30 | 2025-09-30 | 0 |
| intervention_history.csv | snapshot_date | 2025-09-30 | 2025-09-30 | 0 |
| churn_labels.csv | snapshot_date | 2025-09-30 | 2025-09-30 | 0 |
| rfm_modeling_snapshot.csv | snapshot_date | 2025-09-30 | 2025-09-30 | 0 |

- `orders.csv` spans `2024-01-09` to `2025-11-29`, so it includes both feature-period orders and label-window orders.
- 8,137 orders are on or before the snapshot date and are eligible for feature engineering after normal data-quality checks.
- 1,872 orders are after `2025-09-30` and must not be used as predictors.
- 1,872 orders fall inside the target window `2025-10-01` to `2025-11-29`.
- `support_tickets.csv` ends on the snapshot date and has no ticket dates after the snapshot.

## Outliers

IQR-based outlier scan on numeric columns:

| table | column | lower_bound | upper_bound | outlier_rows | outlier_pct |
| --- | --- | --- | --- | --- | --- |
| orders.csv | gross_amount | -304.79 | 1659.53 | 429 | 5.27 |
| orders.csv | quantity | -0.5 | 3.5 | 247 | 3.04 |
| web_events_snapshot.csv | wishlist_adds_30d | -1.5 | 2.5 | 180 | 7.5 |
| rfm_modeling_snapshot.csv | wishlist_adds_30d | -1.5 | 2.5 | 180 | 7.5 |
| rfm_modeling_snapshot.csv | frequency_180d | -0.5 | 3.5 | 172 | 7.17 |
| web_events_snapshot.csv | campaign_clicks_30d | -1.5 | 2.5 | 128 | 5.33 |
| rfm_modeling_snapshot.csv | campaign_clicks_30d | -1.5 | 2.5 | 128 | 5.33 |
| rfm_modeling_snapshot.csv | abandoned_carts_30d | -1.5 | 2.5 | 108 | 4.5 |
| web_events_snapshot.csv | abandoned_carts_30d | -1.5 | 2.5 | 108 | 4.5 |
| rfm_modeling_snapshot.csv | monetary_180d | -1399.09 | 3529.87 | 85 | 3.54 |
| web_events_snapshot.csv | cart_adds_30d | -3.0 | 5.0 | 77 | 3.21 |
| rfm_modeling_snapshot.csv | cart_adds_30d | -3.0 | 5.0 | 77 | 3.21 |
| rfm_modeling_snapshot.csv | recency_days | -131.0 | 285.0 | 67 | 2.79 |
| rfm_modeling_snapshot.csv | avg_rating_180d | 2.0 | 6.0 | 64 | 2.67 |
| rfm_modeling_snapshot.csv | category_diversity_180d | -0.5 | 3.5 | 52 | 2.17 |
| web_events_snapshot.csv | product_views_30d | -33.5 | 74.5 | 46 | 1.92 |
| rfm_modeling_snapshot.csv | product_views_30d | -33.5 | 74.5 | 46 | 1.92 |
| rfm_modeling_snapshot.csv | sessions_30d | -7.0 | 17.0 | 27 | 1.12 |
| web_events_snapshot.csv | sessions_30d | -7.0 | 17.0 | 27 | 1.12 |
| orders.csv | discount_pct | -0.08 | 0.64 | 22 | 0.27 |

- `orders.csv` has high-side outliers in `gross_amount`; the maximum pre-snapshot order value is INR 24,789.38.
- Web and support activity outliers are activity-intensity signals, not automatic errors, but they should be checked before modeling.

## Leakage Warnings

- Do not use the 1,872 post-snapshot rows in `orders.csv` as features.
- Do not use `churn_next_60d` as an input column.
- Do not use `split` as an input column; it is only for train/validation/test partitioning.
- Do not use constant `snapshot_date` columns as predictors.
- 129 pre-snapshot orders have `order_date + delivery_days` after `2025-09-30`; `delivery_days`, `returned`, and `rating` need caution.
- 54 support tickets have `ticket_date + resolution_hours` after the snapshot; final `resolution_hours` and `reopened` status may be future-known for those cases.
- `manual_priority_bucket` is described as pre-snapshot, but should be audited before production use because CRM priority labels can encode prior model scores or human risk judgments.

## EDA Findings From Source Outputs

- Overall churn rate is 47.0% (1,127 churners out of 2,400 customers).
- Highest churn by campaign type: `new_launch` at 51.0% across 498 customers.
- Lowest churn by campaign type: `none` at 45.2% across 507 customers.
- Manual priority buckets separate churn risk: `high` has 74.7% churn versus `low` at 10.0%.
- Customers with no loyalty tier have 48.3% churn; `Platinum` customers have 37.1% churn.
