# Part 1 Business Memo

## Executive Summary

The Part 1 audit confirms a complete 2,400-customer churn analysis base, with `customer_id` joining all files and `churn_next_60d` supplied only in `churn_labels.csv`. The observed churn rate is 47.0%.

The biggest modeling risk is leakage from `orders.csv`: 1,872 rows occur after the snapshot date and 1,872 of those are inside the target window used to create churn labels.

## Dataset-Backed Business Insights

1. Churn is nearly balanced: 1,127 customers churned and 1,273 did not churn.
2. Support coverage is uneven: 1,247 customers have support tickets and 1,153 have none.
3. Campaign response differs by last campaign received: `new_launch` customers show the highest churn rate at 51.0%, while `none` customers show the lowest at 45.2%.
4. CRM priority is directionally meaningful in the raw data: `high` priority customers churn at 74.7% compared with 10.0% for `low` priority customers.
5. Loyalty status separates risk: customers with missing/no loyalty tier churn at 48.3%, while `Platinum` customers churn at 37.1%.
6. The order table requires strict time filtering because it contains 1,872 post-snapshot orders and only 8,137 pre-snapshot orders are eligible for features.

## Churn-Risk Hypotheses To Test Later

1. Customers with older last purchase dates have higher churn risk than customers with recent pre-snapshot purchases.
2. Customers with low 30-day web/app engagement have higher churn risk than customers with high recent engagement.
3. Customers with more abandoned carts and fewer campaign clicks are more likely to churn because intent is not converting into purchase.
4. Customers with negative support sentiment, reopened tickets, or long resolution times have higher churn risk.
5. Customers receiving no campaign or low-touch campaigns may have higher churn than customers receiving stronger retention offers.
6. Customers without loyalty enrollment have higher churn risk than loyalty-tier customers, especially compared with `Platinum` customers.
7. Customers assigned to the CRM `high` priority bucket are more likely to churn than `medium` or `low` buckets.

## Recommended Part 2 Preparation

- Build all order features from rows where `order_date <= 2025-09-30` only.
- Keep `churn_next_60d` and `split` outside the feature matrix.
- Aggregate order and support tables to one row per customer before joining labels.
- Treat missing `loyalty_tier`, missing `skin_type`, missing order ratings, and no-ticket customers as explicit states.
- Review near-snapshot outcome fields before using `delivery_days`, `returned`, `rating`, `resolution_hours`, or `reopened`.
