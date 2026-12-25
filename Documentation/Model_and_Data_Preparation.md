# Data model and preparation

## Evidence and scope

Inspected: the provided XLSX's worksheet metadata and source header row, the PBIX archive's report/page/visual JSON, saved DiagramLayout, four screenshots and internship report. The compressed DataModel was not executed in Power BI Desktop. Exact model expressions, Power Query steps and row-level quality are unverified.

## Actual diagram nodes

| Table visible in saved diagram | Verified use |
| --- | --- |
| Sheet1 | Node exists; source query/load state not independently verified |
| FactSales | Holds the measures and columns referenced by all four report pages |
| DimDate | Supplies Year-Month on Executive Overview and Month_Start_Date on Predictive Analytics |

The report document describes Fact_Orders, Dim_Customer, Dim_Product, Dim_Geography and Dim_Date as a star-schema design. Those names are not confirmed in the supplied PBIX diagram; do not claim that five-table schema was implemented. Inspect Model view to confirm relationships/cardinality, direction, date table marking and active connections.

## Data preparation

The internship report describes source ingestion, header promotion, type changes, text trimming/cleaning, null/error filtering, duplicate removal, derived categories, query referencing and renaming. These are documented intentions/reported steps, not an independently extracted Power Query pipeline. The supplied source is XLSX, whereas the report describes CSV extracts. The actual connected source may differ.

Visual field references establish the existence of these names in FactSales: Calculated_Net_Sales, Fraud_Risk_Category, Age_Group. Their exact expressions, source steps, boundary values and whether they are M or DAX calculated columns require verification.

## Evidence needed to complete verification

1. Power BI Desktop > Transform data: screenshot the full query list and Applied Steps for each relevant query; export Advanced Editor M text (redact local paths and secrets).
2. Model view: screenshot every relationship with cardinality and cross-filter direction, plus table list.
3. Select all named measures and derived columns: copy the actual formula bar expressions, including format settings.
4. For forecast configuration: capture Analytics pane, unit, horizon, confidence interval and both saved forecast overlays; supply the calculation/validation for projected growth and R².

## Recommended quality checks (future work)

Profile nulls and duplicate rows; compare source rows with loaded rows; check uniqueness of candidate IDs and date keys; reconcile transaction counts with distinct orders; validate units, discounts, net sales and profit definitions; verify slicer interactions and KPI denominators.
