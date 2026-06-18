# Dataset Overview

This project contains a D2C customer churn dataset built around a single snapshot date.

- Snapshot date: `2025-09-30`
- Target window: `2025-10-01` to `2025-11-29`
- Customer universe: 2,400 customers
- Entity join key: `customer_id`
- Target: `churn_next_60d`
- Modeling status: analysis only; no models generated

## Target Definition

`churn_next_60d` is defined in `churn_labels.csv`.

- `1`: customer made no purchase during the 60-day target window after the snapshot.
- `0`: customer made at least one purchase during the 60-day target window.

Observed target distribution:

| churn_next_60d | Meaning | Rows |
|---|---|---:|
| 0 | Purchased in target window | 1,273 |
| 1 | Did not purchase in target window | 1,127 |

Pre-assigned split distribution:

| Split | Rows |
|---|---:|
| train | 1,728 |
| validation | 336 |
| test | 336 |

## Tables And Schemas

| Table | Rows | Columns | Primary key / grain | Notes |
|---|---:|---:|---|---|
| `customers.csv` | 2,400 | 9 | `customer_id`; one row per customer | Static profile and acquisition attributes as of snapshot |
| `orders.csv` | 10,009 | 10 | `order_id`; one row per order line | Contains both pre-snapshot and post-snapshot orders |
| `support_tickets.csv` | 1,921 | 8 | `ticket_id`; one row per support ticket | 1,247 customers have at least one ticket |
| `web_events_snapshot.csv` | 2,400 | 10 | `customer_id`; one row per customer | 30-day web/app activity ending on snapshot date |
| `intervention_history.csv` | 2,400 | 5 | `customer_id`; one row per customer | Most recent retention intervention before snapshot |
| `churn_labels.csv` | 2,400 | 4 | `customer_id`; one row per customer | Target and train/validation/test split |
| `rfm_modeling_snapshot.csv` | 2,400 | 29 | `customer_id`; one row per customer | Pre-built modeling table with safe snapshot features, plus target and split |
| `DATA_DICTIONARY.md` | n/a | n/a | n/a | Documentation for columns, target, joins, and known quality issues |

### `customers.csv`

Columns:

`customer_id`, `signup_date`, `city_tier`, `age_group`, `acquisition_channel`, `loyalty_tier`, `preferred_category`, `skin_type`, `marketing_consent`

Key observations:

- Unique `customer_id` count: 2,400.
- Signup date range: `2024-01-01` to `2025-09-15`.
- Nullable fields: `loyalty_tier`, `skin_type`.
- Candidate features: `city_tier`, `age_group`, `acquisition_channel`, `loyalty_tier`, `preferred_category`, `skin_type`, `marketing_consent`, and derived tenure from `signup_date`.
- Do not use directly as predictive features: `customer_id`; raw `signup_date` should generally be transformed into `days_since_signup`.

### `orders.csv`

Columns:

`order_id`, `customer_id`, `order_date`, `category`, `quantity`, `gross_amount`, `discount_pct`, `delivery_days`, `returned`, `rating`

Key observations:

- Unique `order_id` count: 10,009.
- Unique `customer_id` count: 2,400.
- Order date range: `2024-01-09` to `2025-11-29`.
- Orders on or before snapshot: 8,137.
- Orders after snapshot: 1,872.
- Duplicate-like order IDs with `_DUP` suffix: 12.
- Candidate features should be aggregated using only orders where `order_date <= 2025-09-30`, such as recency, frequency, spend, average discount, return rate, average rating, category diversity, preferred purchased category, and recent purchase trends.
- Do not use directly as predictive features: `order_id`, post-snapshot rows, and any aggregates computed with `order_date > 2025-09-30`.
- Leakage caution: `delivery_days`, `returned`, and `rating` may only be safe for orders whose delivery/return/rating outcome was known by the snapshot date. For orders placed very close to `2025-09-30`, audit whether these outcomes occurred after the snapshot before using them.

### `support_tickets.csv`

Columns:

`ticket_id`, `customer_id`, `ticket_date`, `issue_type`, `support_channel`, `resolution_hours`, `sentiment_score`, `reopened`

Key observations:

- Unique `ticket_id` count: 1,921.
- Unique `customer_id` count: 1,247.
- Ticket date range: `2024-01-13` to `2025-09-30`.
- Candidate features: ticket count, recent ticket count, issue-type counts, support-channel mix, average/max resolution hours, negative sentiment rate, average sentiment, reopened rate, and days since last ticket.
- Do not use directly as predictive features: `ticket_id`; raw `ticket_date` should generally be transformed into recency/count windows.
- Leakage caution: if tickets opened on `2025-09-30` were resolved after the snapshot, `resolution_hours`, `sentiment_score`, or `reopened` could leak future information depending on how those values were generated.

### `web_events_snapshot.csv`

Columns:

`customer_id`, `snapshot_date`, `sessions_30d`, `product_views_30d`, `cart_adds_30d`, `wishlist_adds_30d`, `abandoned_carts_30d`, `email_opens_30d`, `campaign_clicks_30d`, `last_visit_days_ago`

Key observations:

- Unique `customer_id` count: 2,400.
- Snapshot date: always `2025-09-30`.
- Activity window: 30 days ending on the snapshot date.
- Candidate features: all behavioral count and recency fields except identifiers/constants.
- Do not use directly as predictive features: `customer_id`, `snapshot_date`.

### `intervention_history.csv`

Columns:

`customer_id`, `snapshot_date`, `last_campaign_received`, `last_campaign_cost`, `manual_priority_bucket`

Key observations:

- Unique `customer_id` count: 2,400.
- Snapshot date: always `2025-09-30`.
- Candidate features: `last_campaign_received`, `last_campaign_cost`, `manual_priority_bucket`.
- Do not use directly as predictive features: `customer_id`, `snapshot_date`.
- Leakage caution: `manual_priority_bucket` is described as assigned before the snapshot, so it can be used as a baseline/signal. Still, audit how it was assigned because manual risk labels sometimes encode information from previous churn models, business rules, or campaign outcomes.

### `churn_labels.csv`

Columns:

`customer_id`, `snapshot_date`, `churn_next_60d`, `split`

Key observations:

- Unique `customer_id` count: 2,400.
- Snapshot date: always `2025-09-30`.
- This is the authoritative target table.
- Use `split` for evaluation partitioning, not as a model feature.
- Do not use as predictive features: `customer_id`, `snapshot_date`, `churn_next_60d`, `split`.

### `rfm_modeling_snapshot.csv`

Columns:

`customer_id`, `snapshot_date`, `city_tier`, `age_group`, `acquisition_channel`, `loyalty_tier`, `preferred_category`, `marketing_consent`, `recency_days`, `frequency_180d`, `monetary_180d`, `return_rate_180d`, `avg_discount_pct_180d`, `avg_rating_180d`, `category_diversity_180d`, `ticket_count_90d`, `negative_ticket_rate_90d`, `avg_resolution_hours_90d`, `days_since_signup`, `sessions_30d`, `product_views_30d`, `cart_adds_30d`, `wishlist_adds_30d`, `abandoned_carts_30d`, `email_opens_30d`, `campaign_clicks_30d`, `last_visit_days_ago`, `churn_next_60d`, `split`

Key observations:

- Unique `customer_id` count: 2,400.
- Snapshot date: always `2025-09-30`.
- This table is already aggregated at the customer-snapshot grain.
- Candidate features: all profile, RFM, support, tenure, and web activity columns except identifiers/constants/target/split.
- Do not use as predictive features: `customer_id`, `snapshot_date`, `churn_next_60d`, `split`.

## Relationships And Joins

`customers.csv` is the customer universe and should be the base table for analysis.

| Left table | Right table | Join key | Cardinality |
|---|---|---|---|
| `customers.csv` | `orders.csv` | `customer_id` | one-to-many |
| `customers.csv` | `support_tickets.csv` | `customer_id` | one-to-many |
| `customers.csv` | `web_events_snapshot.csv` | `customer_id` | one-to-one |
| `customers.csv` | `intervention_history.csv` | `customer_id` | one-to-one |
| `customers.csv` | `churn_labels.csv` | `customer_id` | one-to-one |
| `customers.csv` | `rfm_modeling_snapshot.csv` | `customer_id` | one-to-one |

Recommended modeling join pattern:

1. Start from `customers.csv`.
2. Left join customer-level aggregates from pre-snapshot `orders.csv`.
3. Left join customer-level aggregates from pre-snapshot `support_tickets.csv`.
4. Left join `web_events_snapshot.csv`.
5. Optionally left join `intervention_history.csv`.
6. Left join `churn_labels.csv` to attach `churn_next_60d` and `split`.

Alternatively, use `rfm_modeling_snapshot.csv` as the feature table and drop non-feature columns before modeling.

## Candidate Feature Groups

Customer profile:

- `city_tier`
- `age_group`
- `acquisition_channel`
- `loyalty_tier`
- `preferred_category`
- `skin_type`
- `marketing_consent`
- `days_since_signup` derived from `signup_date`

Order behavior, pre-snapshot only:

- `recency_days`
- `frequency_180d`
- `monetary_180d`
- average order value
- total quantity
- category diversity
- dominant purchased category
- return rate
- average discount
- average rating
- days since last order

Support behavior, pre-snapshot only:

- ticket count
- ticket count in recent windows such as 30/60/90 days
- issue-type counts or proportions
- support-channel mix
- average sentiment
- negative ticket rate
- reopened rate
- average resolution hours
- days since last ticket

Web and campaign behavior:

- `sessions_30d`
- `product_views_30d`
- `cart_adds_30d`
- `wishlist_adds_30d`
- `abandoned_carts_30d`
- `email_opens_30d`
- `campaign_clicks_30d`
- `last_visit_days_ago`
- `last_campaign_received`
- `last_campaign_cost`
- `manual_priority_bucket`

## Columns Not To Use For Prediction

Never use these as model input features:

| Table | Columns |
|---|---|
| `customers.csv` | `customer_id`; raw `signup_date` unless converted to snapshot-safe tenure |
| `orders.csv` | `order_id`; any row where `order_date > 2025-09-30`; raw future-aware aggregates; raw `order_date` unless converted to snapshot-safe recency/window features |
| `support_tickets.csv` | `ticket_id`; raw `ticket_date` unless converted to snapshot-safe recency/window features |
| `web_events_snapshot.csv` | `customer_id`, `snapshot_date` |
| `intervention_history.csv` | `customer_id`, `snapshot_date` |
| `churn_labels.csv` | `customer_id`, `snapshot_date`, `churn_next_60d`, `split` |
| `rfm_modeling_snapshot.csv` | `customer_id`, `snapshot_date`, `churn_next_60d`, `split` |

## Leakage Risks

1. Post-snapshot orders in `orders.csv`: 1,872 rows have `order_date > 2025-09-30`. These rows directly determine whether a customer churned and must not be used for feature engineering.
2. Target column: `churn_next_60d` must only be used as the label, never as a feature.
3. Split column: `split` should control train/validation/test assignment, never serve as a model input.
4. Snapshot constants: `snapshot_date` is constant in snapshot tables and should not be a predictive feature.
5. Outcome fields near the snapshot: `delivery_days`, `returned`, `rating`, ticket `resolution_hours`, ticket `sentiment_score`, and `reopened` are potentially leaky if their final values were only known after `2025-09-30`.
6. Manual CRM labels: `manual_priority_bucket` is pre-snapshot according to the dictionary, but should be treated with care because manual priority fields can encode prior model scores, business interventions, or human knowledge not otherwise available to a production scoring process.
7. Pre-built modeling table: `rfm_modeling_snapshot.csv` includes both safe features and non-features. Drop `churn_next_60d` and `split` before fitting; keep `split` outside the feature matrix for evaluation.

## Data Quality Notes

- `orders.csv` contains 12 duplicate-like `order_id` values ending with `_DUP`.
- `customers.csv` has missing values in `loyalty_tier` and `skin_type`.
- `orders.csv` has missing values in `rating`.
- `orders.csv` includes high `gross_amount` outliers.
- Not every customer has support tickets; this is expected.
- One-to-many source tables need customer-level aggregation before joining to the customer-level label table.
