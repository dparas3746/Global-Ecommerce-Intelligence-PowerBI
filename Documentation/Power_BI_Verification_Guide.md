# Power BI verification and safe metadata export

## Current verification status

The report definitions and saved model diagram were inspected directly from the supplied PBIX. The model's compressed DataModel uses XPress9 and could not be opened in the available environment. Accordingly, the existing measure inventory and data preparation documentation identify verified visual references but do not assert unextracted expressions or M steps as fact.

This guide describes how the project owner can supply precise technical evidence from the original report on Windows, without publishing the binary model or source records.

## 1. Export exact DAX measures and calculated columns

1. Open the original PBIX in Microsoft Power BI Desktop.
2. Choose **DAX query view** from the left navigation.
3. Open [Semantic_Model_Metadata_Export.dax](Semantic_Model_Metadata_Export.dax). Copy the first EVALUATE query and run it in Power BI Desktop.
4. Copy the resulting metadata grid to a local spreadsheet or text file. Repeat for the calculated columns, relationships and tables queries, running them separately.
5. Check the Expression column contains the formulas. If it is unavailable or blank, use TMDL view as described below.
6. Review metadata for secrets or sensitive literal values before sharing. Do not export any source transaction rows.

These queries read existing model metadata. They are not newly implemented project measures and do not alter the semantic model.

### Alternative: TMDL view

In a compatible Power BI Desktop version, open **TMDL view** and drag the relevant tables or measure objects from the Data pane into the editor, or use the object's Script TMDL action. Copy the generated definitions into text files for review. Do not click Apply; no changes are necessary to inspect the model. The resulting script may include source paths, M expressions or sensitive literals, so review and redact these before sharing.

## 2. Export exact Power Query M and applied steps

1. Choose **Home > Transform data** in Power BI Desktop.
2. For each query, note its name and select it in the query list.
3. Under **Query Settings > Applied Steps**, record the ordered step names.
4. Select **View > Advanced Editor** and copy the complete M expression into a text file named after that query.
5. Cancel the editor without making any changes; repeat for all relevant queries, including staging queries and parameters.
6. Replace private Windows paths, access tokens, passwords, personal identifiers and private source URLs with clear redaction markers. Do not include any source preview or raw customer records.

After receipt, the actual steps can be documented in execution order with their inputs, transformations, output columns and purpose. In particular, verify whether net sales, risk categories and age groups are derived by Power Query or DAX.

## 3. Verify model relationships and forecasting

- Capture Model view or export relationship metadata to establish table names, join columns, cardinality, filter direction and active/inactive status.
- Capture the Forecast settings in the Analytics pane for the predictive page.
- Verify the actual selected time unit, forecast length and confidence interval; inspect the named growth and model confidence measure expressions. Keep reported forecast values distinguished from validated forecasting metrics.

## 4. Public distribution status

- **PBIX:** not distributed; the original embeds a large semantic model and may contain restricted data.
- **XLSX:** not distributed; data provenance, rights and whether identity-like fields are synthetic are not confirmed.
- **License:** none granted at present. Project ownership, license scope and rights in all components must be established before publication.
- The aggregate dashboard screenshots and existing portfolio documentation may be reviewed publicly; model/source exports must be screened for sensitive information before adding them.

## Official references

- [INFO.VIEW.MEASURES (DAX)](https://learn.microsoft.com/en-us/dax/info-view-measures-function-dax)
- [INFO.VIEW.COLUMNS (DAX)](https://learn.microsoft.com/en-us/dax/info-view-columns-function-dax)
- [INFO functions (DAX)](https://learn.microsoft.com/en-us/dax/info-functions-dax)
- [TMDL view in Power BI](https://learn.microsoft.com/en-us/power-bi/transform-model/desktop-tmdl-view)
- [Power Query overview and Advanced Editor](https://learn.microsoft.com/en-us/power-bi/desktop-query-overview)
