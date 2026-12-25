# Report functionality and insights

The supplied PBIX has four saved report pages at 1920 × 1080 layout resolution. Screenshots are original supplied previews. Page layout and field bindings were inspected; live slicer interaction and drill behavior were not tested.

| Page | Visuals and filters |
| --- | --- |
| Executive Overview | Six financial/customer cards, monthly line chart with order/revenue/profit tooltips, category donut, market bars and category matrix; date, country, category, payment and segment slicers |
| Customer Analytics | Four cards; risk matrix; engagement scatter by segment; age-group/gender revenue columns; sentiment donut; date, country, category and segment slicers |
| Operations | Four cards; lead-time bar; fulfilment-status columns; warehouse chart; country/warehouse matrix; date, country, category and shipping-method slicers |
| Predictive Analytics | Five cards; monthly line chart with Forecast objects; decomposition tree; Key Influencers; insights text; date, country, category and segment slicers |

## Observed findings

- Electronics: $139.87M (34.68% of displayed revenue); Home: $87.83M (21.78%); Sports: $72.92M (18.08%); Health: $57.47M (14.25%); Clothing: $45.21M (11.21%). These are rounded screenshot values.
- Revenue shares total 100%; margin varies little between categories (39.85–39.94% in the matrix).
- Negative reviews represent 40.02% of the displayed sentiment donut; positive 40.00%, neutral 19.98%. These are counts of non-null order IDs grouped by sentiment, not necessarily distinct customers or reviews.
- Displayed transaction counts by risk tier: High 298,021; Low 299,965; Medium 399,333; total 991,930. Tier sums exceed the displayed grand total, so use the totals cautiously and confirm distinct-count behavior.
- The Operations KPI displays average delivery days of 7.51, but the lead-time chart sums days; do not conclude that premium shipping offers equal speed without a corrected mean comparison.
- The predictive page contains forecast configuration records with 95% confidence levels and two different forecast parameter sets. The screenshot labels the horizon six months. Establish which forecast is active, confirm the time unit, and reconcile the forecast chart with the Q4 card and narrative.
- Key Influencers is configured with Calculated_Net_Sales as target and segment, shipping method, age group and category as explanatory fields. The screenshot indicates Electronics as an influencer; this is an association, not causal evidence. The reported $382.20 lift and baseline should be checked in the live visual rather than used as independently verified results.

## Recommendations

Investigate Electronics demand and contribution margin; review negative feedback in context; compare actual fraud outcomes by score band; validate average lead times for each shipping method; compute freight per fulfilled order before altering vendor mix; use a validated forecast as one input, not the sole basis for inventory commitments.

## Publication QA

- Reconcile source record count, order IDs and distinct customer counts.
- Correct mislabeled aggregations, date range, Q4 card and percentage units; preserve originals until the owner approves edits.
- Verify live slicer/cross-filter behavior and re-capture clean report-only screenshots if desired.
- Validate growth and R² with a documented methodology and holdout evaluation.
- Confirm dataset origin/licensing, synthetic identity fields and all embedded connections before any public sharing.
