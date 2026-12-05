# Marketing-Analytics

# E-commerce Analytics with Google Analytics 4 (GA4) and BigQuery

This repository contains SQL queries and Python code for analyzing and visualizing e-commerce data using Google Analytics 4 (GA4) data in BigQuery.

## Table of Contents
1. [E-commerce Funnel Analysis](#e-commerce-funnel-analysis)
2. [Funnel Visualization](#funnel-visualization)
3. [Additional E-commerce Metrics](#additional-e-commerce-metrics)
   - [Conversion Rate](#conversion-rate)
   - [Average Order Value (AOV)](#average-order-value-aov)
   - [Customer Revenue and Lifespan](#customer-revenue-and-lifespan-historical)
   - [Cart Abandonment Rate](#cart-abandonment-rate)
   - [Return on Ad Spend (ROAS)](#return-on-ad-spend-roas)

## E-commerce Funnel Analysis

The following SQL query creates a daily e-commerce funnel from the GA4 export in BigQuery. It counts both sessions and unique users, and it is strict: a step only counts if it happened after the previous step in the same session.

```sql
-- E-commerce funnel analysis using GA4 data in BigQuery
-- Steps must happen in order within the same session: view_item > add_to_cart > begin_checkout > purchase
-- Returns both sessions and unique users, per day, plus a total row for the whole period (day is NULL)
WITH events AS (
  SELECT
    user_pseudo_id,
    (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id') AS session_id,
    PARSE_DATE('%Y%m%d', event_date) AS day,
    event_name,
    event_timestamp
  FROM
    `your_project_id.your_dataset_id.events_*`
  WHERE
    _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
    AND event_name IN ('view_item', 'add_to_cart', 'begin_checkout', 'purchase')
),

sessions AS (
  -- one row per session: first product view and every time of the later steps
  SELECT
    user_pseudo_id,
    session_id,
    MIN(day) AS day,
    MIN(IF(event_name = 'view_item', event_timestamp, NULL)) AS t_view,
    ARRAY_AGG(IF(event_name = 'add_to_cart',    event_timestamp, NULL) IGNORE NULLS) AS carts,
    ARRAY_AGG(IF(event_name = 'begin_checkout', event_timestamp, NULL) IGNORE NULLS) AS checkouts,
    ARRAY_AGG(IF(event_name = 'purchase',       event_timestamp, NULL) IGNORE NULLS) AS purchases
  FROM events
  WHERE session_id IS NOT NULL
  GROUP BY user_pseudo_id, session_id
),

step_cart AS (
  -- first add_to_cart that happened after the view
  SELECT *, (SELECT MIN(t) FROM UNNEST(carts) AS t WHERE t >= t_view) AS t_cart
  FROM sessions
),

step_checkout AS (
  SELECT *, (SELECT MIN(t) FROM UNNEST(checkouts) AS t WHERE t >= t_cart) AS t_checkout
  FROM step_cart
),

step_purchase AS (
  SELECT *, (SELECT MIN(t) FROM UNNEST(purchases) AS t WHERE t >= t_checkout) AS t_purchase
  FROM step_checkout
),

totals AS (
  SELECT
    day,

    -- sessions
    COUNTIF(t_view     IS NOT NULL) AS sessions_view_item,
    COUNTIF(t_cart     IS NOT NULL) AS sessions_add_to_cart,
    COUNTIF(t_checkout IS NOT NULL) AS sessions_begin_checkout,
    COUNTIF(t_purchase IS NOT NULL) AS sessions_purchase,

    -- unique users
    COUNT(DISTINCT IF(t_view     IS NOT NULL, user_pseudo_id, NULL)) AS users_view_item,
    COUNT(DISTINCT IF(t_cart     IS NOT NULL, user_pseudo_id, NULL)) AS users_add_to_cart,
    COUNT(DISTINCT IF(t_checkout IS NOT NULL, user_pseudo_id, NULL)) AS users_begin_checkout,
    COUNT(DISTINCT IF(t_purchase IS NOT NULL, user_pseudo_id, NULL)) AS users_purchase
  FROM step_purchase
  GROUP BY ROLLUP (day)
)

SELECT
  *,
  ROUND(SAFE_DIVIDE(sessions_add_to_cart,    sessions_view_item)      * 100, 2) AS session_view_to_cart_pct,
  ROUND(SAFE_DIVIDE(sessions_begin_checkout, sessions_add_to_cart)    * 100, 2) AS session_cart_to_checkout_pct,
  ROUND(SAFE_DIVIDE(sessions_purchase,       sessions_begin_checkout) * 100, 2) AS session_checkout_to_purchase_pct,
  ROUND(SAFE_DIVIDE(sessions_purchase,       sessions_view_item)      * 100, 2) AS session_overall_pct,
  ROUND(SAFE_DIVIDE(users_add_to_cart,       users_view_item)         * 100, 2) AS user_view_to_cart_pct,
  ROUND(SAFE_DIVIDE(users_begin_checkout,    users_add_to_cart)       * 100, 2) AS user_cart_to_checkout_pct,
  ROUND(SAFE_DIVIDE(users_purchase,          users_begin_checkout)    * 100, 2) AS user_checkout_to_purchase_pct,
  ROUND(SAFE_DIVIDE(users_purchase,          users_view_item)         * 100, 2) AS user_overall_pct
FROM totals
ORDER BY day
```

Notes:
- Unique users are counted per day and, in the total row, over the whole period. Daily users do not add up to the total.
- A user counts in a step if at least one of their sessions reached it in order.
- `page_location` is not a column of the GA4 export (it lives in `event_params`), so the product view uses the standard `view_item` event.
- `event_date` is already a `STRING` column in the export (`YYYYMMDD`), so the date alias is called `day` to avoid a name clash.
- Sessions without `ga_session_id` (for example some sessions without analytics consent) are excluded.
- A purchase made in a later session than the product view does not count here; that would need a multi-session funnel by user.

## Funnel Visualization

Visualize the e-commerce funnel:

```python
import plotly.graph_objects as go
from plotly.subplots import make_subplots

# Sample data: replace with the total row of the query (the one where day is NULL)
stages = ['View Item', 'Add to Cart', 'Begin Checkout', 'Purchase']
sessions = [14000, 3800, 1900, 1200]
users = [10000, 3000, 1500, 1000]

fig = make_subplots(rows=1, cols=2, subplot_titles=('Sessions', 'Unique users'))
for col, (name, values) in enumerate([('Sessions', sessions), ('Unique users', users)], start=1):
    fig.add_trace(go.Funnel(name=name, y=stages, x=values, textinfo='value+percent initial'),
                  row=1, col=col)

fig.update_layout(title='E-commerce Funnel', width=1100, height=500, showlegend=False)
fig.show()
```

To use this script:
1. Install the required libraries: `pip install plotly pandas`
2. Replace the sample numbers with the total row of the query
3. Run the script to generate an interactive funnel chart

## E-commerce Metrics

All queries use the same placeholders (`your_project_id`, `your_dataset_id`) and the same date range as above.

### Conversion Rate

Share of users with at least one purchase, per day.

```sql
SELECT
  PARSE_DATE('%Y%m%d', event_date) AS day,
  SAFE_DIVIDE(
    COUNT(DISTINCT IF(event_name = 'purchase', user_pseudo_id, NULL)),
    COUNT(DISTINCT user_pseudo_id)
  ) AS user_conversion_rate
FROM
  `your_project_id.your_dataset_id.events_*`
WHERE
  _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
GROUP BY
  day
ORDER BY
  day
```

### Average Order Value (AOV)

Revenue divided by distinct transactions. If your implementation can fire the same `purchase` event twice (same `transaction_id`), deduplicate the events first, because the revenue would be summed twice.

```sql
SELECT
  PARSE_DATE('%Y%m%d', event_date) AS day,
  SAFE_DIVIDE(
    SUM(ecommerce.purchase_revenue),
    COUNT(DISTINCT ecommerce.transaction_id)
  ) AS aov
FROM
  `your_project_id.your_dataset_id.events_*`
WHERE
  _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
  AND event_name = 'purchase'
GROUP BY
  day
ORDER BY
  day
```

### Customer Revenue and Lifespan (historical)

Revenue per purchasing user and the time between their first and last purchase in the period.

```sql
WITH customer_purchases AS (
  SELECT
    user_pseudo_id,
    SUM(ecommerce.purchase_revenue) AS total_revenue,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS first_purchase_date,
    MAX(PARSE_DATE('%Y%m%d', event_date)) AS last_purchase_date
  FROM
    `your_project_id.your_dataset_id.events_*`
  WHERE
    _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
    AND event_name = 'purchase'
  GROUP BY
    user_pseudo_id
)

SELECT
  COUNT(*) AS purchasing_users,
  AVG(total_revenue) AS avg_revenue_per_customer,
  AVG(DATE_DIFF(last_purchase_date, first_purchase_date, DAY)) AS avg_days_between_first_and_last_purchase
FROM
  customer_purchases
```

### Cart Abandonment Rate

Sessions with an `add_to_cart` that did not end in a `purchase`, per day. The purchase has to happen in the same session, after the add to cart.

```sql
WITH sessions AS (
  SELECT
    user_pseudo_id,
    (SELECT value.int_value FROM UNNEST(event_params) WHERE key = 'ga_session_id') AS session_id,
    MIN(PARSE_DATE('%Y%m%d', event_date)) AS day,
    MIN(IF(event_name = 'add_to_cart', event_timestamp, NULL)) AS t_cart,
    MIN(IF(event_name = 'purchase',    event_timestamp, NULL)) AS t_purchase
  FROM
    `your_project_id.your_dataset_id.events_*`
  WHERE
    _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
    AND event_name IN ('add_to_cart', 'purchase')
  GROUP BY
    user_pseudo_id, session_id
  HAVING
    session_id IS NOT NULL
    AND t_cart IS NOT NULL
)

SELECT
  day,
  COUNT(*) AS sessions_with_cart,
  COUNTIF(IFNULL(t_purchase >= t_cart, FALSE)) AS sessions_with_purchase,
  ROUND(SAFE_DIVIDE(COUNTIF(NOT IFNULL(t_purchase >= t_cart, FALSE)), COUNT(*)) * 100, 2) AS cart_abandonment_pct
FROM
  sessions
GROUP BY
  day
ORDER BY
  day
```

### Return on Ad Spend (ROAS)

GA4 does not store ad cost, so the cost has to come from another table, for example the Google Ads or Meta Ads export into BigQuery. The table below (`ad_costs`) is a placeholder with one row per day, source and medium. Revenue is grouped by `traffic_source`, which in the GA4 export is the source that first acquired the user (first touch), not the source of the session of the purchase. Use it as a rough view, not as a final attribution.

```sql
WITH revenue AS (
  SELECT
    PARSE_DATE('%Y%m%d', event_date) AS day,
    traffic_source.source AS source,
    traffic_source.medium AS medium,
    SUM(ecommerce.purchase_revenue) AS total_revenue
  FROM
    `your_project_id.your_dataset_id.events_*`
  WHERE
    _TABLE_SUFFIX BETWEEN '20240101' AND '20240331'
    AND event_name = 'purchase'
  GROUP BY
    day, source, medium
),

costs AS (
  -- placeholder: day (DATE), source, medium, cost (FLOAT64)
  SELECT
    day, source, medium, SUM(cost) AS total_cost
  FROM
    `your_project_id.your_dataset_id.ad_costs`
  WHERE
    day BETWEEN DATE '2024-01-01' AND DATE '2024-03-31'
  GROUP BY
    day, source, medium
)

SELECT
  costs.day,
  costs.source,
  costs.medium,
  costs.total_cost,
  revenue.total_revenue,
  SAFE_DIVIDE(revenue.total_revenue, costs.total_cost) AS roas
FROM
  costs
LEFT JOIN
  revenue
USING (day, source, medium)
ORDER BY
  costs.day, costs.source, costs.medium
```

Remember to replace `your_project_id` and `your_dataset_id` with your actual Google Cloud project ID and BigQuery dataset ID.
