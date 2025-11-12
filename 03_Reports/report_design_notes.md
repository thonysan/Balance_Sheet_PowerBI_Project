📊 Report Design Notes

Project: Consolidated Balance Sheet – Power BI
File: Balance_Sheet.pbix
Folder: /03_Reports/

1️⃣ Overview

The Balance Sheet report provides a dynamic and auditable presentation of financial position data sourced from the _JournalEntries table, modeled and structured through _MappingOrder.
The layout follows standard financial reporting principles with added analytical and audit layers.

Objectives:

Present a hierarchical Balance Sheet (Assets, Liabilities, Equity) in matrix form.

Enable period-over-period comparison and trend review.

Provide visual audit indicators for quick data integrity validation.

Include core ratios for executive summary.

2️⃣ Report Pages
1. Balance Sheet Matrix

Primary visual: Matrix table (hierarchical layout)

Rows: _MappingOrder[Level 3] (financial line items)

Columns: _calendar[Month/Year]

Values: _accumulated_balance

Formatting:

Indent by hierarchy level (Level 1 → Level 3)

Bold for subtotals (e.g., “Total Assets”)

Financial formatting applied: #,##0;(#,##0)

Conditional formatting (gray for inactive or blank rows)

Sorting Logic: Driven by _MappingOrder[Level_3] field — ensures proper reporting order, not alphabetical.

Purpose:
Simulates the official Balance Sheet structure used in financial statements with dynamic drill capability.

2. Key Ratios & Financial Overview

Visuals:

KPI Cards:

Current Ratio

Quick Ratio

Debt-to-Equity

Working Capital

Debt Ratio

Line Chart: Assets vs. Liabilities trend over time.

Gauge (optional): Data Integrity Score (from audit layer).

Formatting:

Corporate palette: muted blues/greys, clean background.

KPIs use red/yellow/green thresholds (automated via DAX).

Purpose:
Quick, at-a-glance view of organizational liquidity, leverage, and financial strength.

3. Audit & Control Panel (if included)

Visuals:

Table of audit flags (failed checks)

Pass/Fail KPIs for balance equation, data completeness, mapping

Gauge: Audit Integrity %

Purpose:
To verify the underlying financial model consistency before external use.

3️⃣ Visual and UX Guidelines
| Element            | Standard                         | Description                                 |
| ------------------ | -------------------------------- | ------------------------------------------- |
| **Color Palette**  | Blue-gray base, white background | Consistent with corporate financial styling |
| **Font**           | Segoe UI / DIN                   | Readable and clean                          |
| **Alignment**      | Numeric fields right-aligned     | Financial readability                       |
| **Date Selection** | Slicer for period                | Filters all visuals synchronously           |
| **Tooltips**       | Contextual                       | Display account details, DAX source measure |
| **Navigation**     | Top menu buttons or icons        | Direct access to pages                      |

4️⃣ Data Binding

| Visual      | Measure / Field                                                                        | Source            |
| ----------- | -------------------------------------------------------------------------------------- | ----------------- |
| Matrix      | `_accumulated_balance`                                                                 | Balance detail    |
| KPI Cards   | `_current_ratio`, `_quick_ratio`, `_debt_to_equity`, `_debt_ratio`, `_working_capital` | Ratio layer       |
| Trend Chart | `_all_assets`, `_all_liabilities`, `_all_equity`                                       | Comparative trend |
| Audit KPIs  | `_BalanceCheck`, `_DataCompleteness`, `_AuditScore`                                    | Audit layer       |


5️⃣ Export & Publication

Published to Power BI Service under Finance Workspace (Internal Use Only).

GitHub repository includes only .pbix and layout documentation (no credentials or data).

Data source paths parameterized through Power Query parameters.

6️⃣ Screenshot Reference

File: Matrix_Layout_Screenshot.png

Shows the main matrix visual structure with hierarchical indentation and subtotal grouping.