# DAX and KPI inventory

## Verified named measure references

The PBIX visual projections reference the following named measures in FactSales. Their DAX definitions are not available from the report JSON; no invented expressions are presented.

| Measure | Display / intended business meaning | Screenshot value |
| --- | --- | ---: |
| Total Revenue | Reported net revenue | $403.29M |
| Total Profit | Reported profit; cost components require verification | $160.95M |
| Total Orders | Reported order count; exact distinct-count logic pending | 992K |
| Average Order Value | Reported average order value | $406.57 |
| Profit Margin % | Reported margin; formula pending | 39.91% |
| Total Customers | Reported customer count; count logic pending | 992K |
| On-Time Delivery Rate % | Reported delivery rate; denominator and SLA logic pending | 0.75 |
| Projected_Growth_Rate | Displayed projection; derivation pending | +14.2% |
| Model_Confidence | Displayed as R²; validation and formula pending | 91.4% |
| Forecast_Horizon | Displayed horizon label; measure formula pending | 6 Months |

## Verified visual-level aggregations (not named DAX measures)

| Visual | Source field | Aggregation |
| --- | --- | --- |
| Average loyalty score | customer_loyalty_score | Average |
| Average fraud risk score | fraud_risk_score | Average |
| Average session minutes | session_duration_minutes | Average |
| Average delivery days card | delivery_days | Average |
| Total freight cost card | shipping_cost_usd | Sum |
| Customer sentiment donut | order_id | Count of non-null values, grouped by review_sentiment |
| Engagement scatter | pages_visited and session_duration_minutes | Average of each; size uses Total Revenue |
| Fraud matrix | discount_amount_usd | Sum |
| Fraud matrix: Total Revenue ($M) | Calculated_Net_Sales | Distinct count (despite revenue label) |
| Delivery-method lead time | delivery_days | Sum (despite average-duration label) |
| Warehouse volume chart | shipping_cost_usd | Sum (freight cost, not volume) |
| Shipping-country matrix: Avg Delivery | delivery_days | Sum (despite average label) |
| Predictive trend / decomposition | Calculated_Net_Sales | Sum |
| Forecasted Q4 Sales card | Calculated_Net_Sales | Minimum (not verified forecast) |

The aggregation details are taken from visual field expressions, not from cached queryRef labels. Native visual labels may be stale or renamed.

## Verification needed

Copy actual DAX measure formulas from Desktop before claiming e.g. DISTINCTCOUNT, DIVIDE, time intelligence, rolling averages or model-accuracy calculations. The displayed revenue/order/profit cards are plausible but not independent tests of their formulas. Recompute metrics against the authorized dataset and reconcile rounding and filter context before publication.
