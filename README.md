# Global E-Commerce Intelligence & Predictive Analytics Suite

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Semantic%20Model-136AB9)
![Excel](https://img.shields.io/badge/Data-Excel-217346?logo=microsoftexcel)
![Scope](https://img.shields.io/badge/Data-Simulation-64748B)

A four-page Microsoft Power BI portfolio project exploring the financial, customer, fraud-risk and operational performance of a simulated global e-commerce business. The report combines descriptive analytics with built-in forecasting and AI-assisted exploratory visuals, making a large transaction dataset easier to interpret and investigate.

![Executive Overview](Screenshots/01-executive-overview.webp)

## Business problem

E-commerce decision-makers need a unified view of revenue, margins, customer engagement, transaction risk and fulfilment performance. Separate metrics can make it difficult to identify high-value categories, investigate customer experience and plan inventory. This project demonstrates how a single interactive BI report can bring these questions together and communicate evidence for decisions.

### Objectives

- Monitor sales, profitability, order volume and average order value.
- Compare product categories and geographic markets.
- Explore customer segments, engagement, demographics, sentiment and fraud-risk tiers.
- Monitor delivery and freight metrics across shipping methods and warehouses.
- Explore revenue trends, forecast scenarios and potential revenue drivers.

## Dataset

| Attribute | Details |
| --- | --- |
| File supplied | `ecommerce_dataset_+1m.xlsx` |
| Worksheet | Sheet1 |
| Declared data extent | 1,000,123 data rows (excluding header); 62 columns |
| Domain | E-commerce transactions and associated customer, product, financial and logistics attributes |
| Data status | Described as simulated in the internship report and dashboard |
| File size | 358.98 MiB |
| Source / redistribution | Original generator, source URL and redistribution permission not yet confirmed |

The row count reflects the workbook's declared used range (A1:BJ1000124), not a complete independent row-by-row audit. See the [data dictionary](Documentation/Data_Dictionary.md) for the exact source headers. The source workbook and PBIX are withheld from this documentation-only package until distribution rights and privacy are checked.

## Tools and implementation

| Technology | Role |
| --- | --- |
| Microsoft Power BI Desktop | Report design, visual configuration and semantic model |
| DAX | Named measures referenced by report visuals |
| Power Query | Data preparation described in the accompanying project report; exact M and applied steps need confirmation |
| Microsoft Excel / XLSX | Supplied source workbook |
| Power BI forecasting and AI visuals | Forecast overlay, decomposition tree and Key Influencers |

The PBIX report definition identifies `Sheet1`, `FactSales` and `DimDate` in its saved model diagram. Visuals primarily reference FactSales, and time-series visuals reference DimDate. Relationship keys, cardinality, active status and exact DAX expressions are not verified because the proprietary compressed semantic model was not opened in Power BI Desktop. The internship report describes a fuller star-schema design and CSV ingestion, but these are not presented as confirmed features of the supplied PBIX.

See [model and data preparation](Documentation/Model_and_Data_Preparation.md) and [DAX and KPI inventory](Documentation/DAX_and_KPIs.md). For the exact formulas and M-query verification workflow, see the [Power BI verification guide](Documentation/Power_BI_Verification_Guide.md) and [metadata inspection queries](Documentation/Semantic_Model_Metadata_Export.dax).

## Dashboard pages

### 1. Executive overview

Financial command center with six KPI cards, monthly revenue trend, category revenue share, geographic bars and a category matrix. Slicers: date, geographic market, product category, payment method and customer segment.

### 2. Customer analytics

![Customer Analytics](Screenshots/02-customer-analytics.webp)

Explores engagement by segment, risk-tier transaction counts and discounts, revenue by age/gender and review sentiment. Slicers: date, market, category and segment.

### 3. Operations

![Operations](Screenshots/03-operations.webp)

Shows delivery days, freight expenses, fulfilment status and warehouse / shipping-country comparisons. Slicers: date, market, category and shipping method. Certain visual aggregations need correction before comparing delivery speed or warehouse volume.

### 4. Predictive analytics

![Predictive Analytics](Screenshots/04-predictive-analytics.webp)

Adds a monthly revenue trend with forecast overlay, decomposition tree (category, country, segment and shipping method), and Key Influencers. These demonstrate exploratory BI capabilities; the forecast and confidence figures are not independently validated. The displayed Q4 card is bound to minimum net sales, not a confirmed quarterly forecast.

## Executive KPI snapshot

Values are transcribed from the supplied screenshots, not live recomputations. The date slicers show 03-02-2024 to 02-02-2026 as displayed.

| KPI | Displayed value |
| --- | ---: |
| Total revenue | $403.29M |
| Total profit | $160.95M |
| Profit margin | 39.91% |
| Total orders | 992K (matrix total 991,930) |
| Average order value | $406.57 |
| Total customers | 992K |
| Average loyalty score | 49.97 |
| Average fraud-risk score | 49.96 |
| Average session duration | 30.51 min |
| Average delivery duration | 7.51 days |
| Total freight cost | 12.51M |
| On-time delivery card | 0.75 (definition pending) |

## Findings and business recommendations

| Observed dashboard finding | Suggested business action |
| --- | --- |
| Electronics accounts for $139.87M (34.68%) of displayed revenue, highest among the five categories. | Investigate unit economics and stock availability before prioritizing inventory. |
| Category margins are narrowly clustered around 39.9%. | Test category-level margin sensitivity instead of relying only on sales volume. |
| Displayed negative review share is 40.02%. | Investigate service issues by category and delivery status; monitor sentiment after interventions. |
| Medium risk is the largest displayed fraud-risk tier (~399K transactions). | Validate score bands, then prioritize reviews based on risk and actual fraud outcomes. |
| Freight costs total approximately $12.51M. | Assess freight cost per order and service-level performance before changing carrier allocations. |

These are interpretations of a simulation, not results from a real retailer. Recommendations are hypotheses for investigation rather than proven interventions. See [dashboard functionality and validation notes](Documentation/Dashboard_and_Insights.md).

## Repository structure

```text
Global-Ecommerce-Intelligence-PowerBI/
├── README.md
├── .gitignore
├── .gitattributes
├── Dashboard/
│   └── README.md
├── Dataset/
│   └── README.md
├── Documentation/
│   ├── Data_Dictionary.md
│   ├── Model_and_Data_Preparation.md
│   ├── DAX_and_KPIs.md
│   ├── Dashboard_and_Insights.md
│   ├── Power_BI_Verification_Guide.md
│   └── Semantic_Model_Metadata_Export.dax
└── Screenshots/
    ├── 01-executive-overview.webp
    ├── 02-customer-analytics.webp
    ├── 03-operations.webp
    └── 04-predictive-analytics.webp
```

## How to view the report

1. Browse the four original [dashboard previews](Screenshots/).
2. Read the technical [documentation](Documentation/).
3. If the report owner later approves redistribution and makes the PBIX available, download it (or use Git LFS if tracked), then open it in a compatible version of Microsoft Power BI Desktop on Windows.
4. Use the report page tabs and slicers to explore the report. To refresh, obtain an authorized source workbook, use **Transform data > Data source settings** to inspect and update source paths as needed, then refresh. The actual source connection and required steps still need confirmation.

## Skills demonstrated

Power BI report development • KPI design • data interpretation • segmentation analysis • finance and operations BI • DAX measure usage • interactive filtering • forecast visualization • AI-assisted exploratory analysis • technical documentation.

## Limitations and future improvements

- Data provenance, usage rights and whether every name/identifier is synthetic remain unconfirmed; the workbook includes customer-name and identifier columns.
- Exact Power Query steps, DAX expressions, relationship configuration and filter behavior require a Desktop review.
- The fraud revenue column uses a distinct-count aggregation, delivery lead-time comparison uses summed days, and the warehouse chart aggregates freight cost rather than order volume. Align titles and aggregations in a future revision.
- Reconcile differing order counts and review denominator definitions before interpreting rates.
- The displayed Q4 sales, projected growth and R² cards are not validated forecasts; check measure definitions, reconcile forecast overlays and establish backtesting using held-out periods.
- Future work: confirm schema, add data-quality tests, correct KPI formatting, validate forecast error and uncertainty, and assess privacy before sharing original data.

## Author

Paras Dupar — Data Analytics portfolio project  
GitHub: [dparas3746](https://github.com/dparas3746)

## Usage and licensing

The screenshots are supplied project previews. No open-source license is granted for the report, source data or third-party materials at this stage. Confirm ownership, source terms and privacy clearance before publishing or redistributing original assets.
