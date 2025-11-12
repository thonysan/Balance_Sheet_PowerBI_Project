📊 DAX Measures Documentation

Project: Consolidated Balance Sheet – Power BI
Layer: Data Modeling / Calculations

This document defines and explains all DAX measures used for the financial statements, audit checks, and key ratios.

🔹 1️⃣ Basic Balance Sheet Measures
_total_balance
_total_balance = 
SUM(
    _JournalEntries[_balance]
)


Aggregates posted GL balances at transaction level.

_subledger_balance
_subledger_balance = 
VAR currentfrom = SELECTEDVALUE(_MappingOrder[FROM])
VAR currentto = SELECTEDVALUE(_MappingOrder[TO])

RETURN
CALCULATE(
    [_total_balance],
    FILTER(
        ALL(_MasterLedger),
        _MasterLedger[Primary Key] >= currentfrom &&
        _MasterLedger[Primary Key] <= currentto
    )
)


Maps balances to Master Ledger account ranges defined in Mapping Order (hierarchy engine).

_blank_rows
_blank_rows =
IF(
    CALCULATE(
        COUNTROWS(_MappingOrder),
        _MappingOrder[Calculation] = "BLANK"
    ),
    0
)


Forces blank subtotals into the matrix — prevents misalignments in visual structure.

_balance_per_month
_balance_per_month =
IF(
    ISBLANK(
        COALESCE(
            [_total_balance],
            [_subledger_balance],
            [_blank_rows]
        )
    ),
    0,
    COALESCE(
        [_total_balance],
        [_subledger_balance],
        [_blank_rows]
    )
)


Unified logic to return one value per mapped element — prevents empty financial lines.

_accumulated_balance
_accumulated_balance =
CALCULATE(
    [_balance_per_month],
    FILTER(
        ALL(_calendar),
        _calendar[Date] <= MAX(_calendar[Date])
    )
)


Converts monthly balances into a running balance as required by the Balance Sheet.

🔹 2️⃣ Level-Based Financial Totals

All these retrieve values by Level 2 category name from _MappingOrder.

_all_assets
_all_assets =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Total Assets"
    )
)

_all_current_assets
_all_current_assets =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Total Current Assets"
    )
)

_all_current_liabilities
_all_current_liabilities =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Total Current Liabilities"
    )
)

_all_deferred_revenue
_all_deferred_revenue =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Deferred Revenue"
    )
)

_all_equity
_all_equity =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Business Equity"
    )
)

_all_inventory
_all_inventory =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Inventory"
    )
)

_all_liabilities
_all_liabilities =
CALCULATE(
    [_accumulated_balance],
    FILTER(
        ALL(_MappingOrder),
        _MappingOrder[Level 2] = "Total Liabilities"
    )
)

🔹 3️⃣ Core Financial Ratios
Current Ratio
_current_ratio =
[_all_current_assets] / [_all_current_liabilities]

Debt Ratio
_debt_ratio =
[_all_liabilities] / [_all_assets]

Debt to Equity
_debt_to_equity =
[_all_liabilities] / [_all_equity]

Quick Ratio
_quick_ratio =
DIVIDE(
    [_all_current_assets] - [_all_inventory],
    [_all_current_liabilities],
    0
)

Working Capital
_working_capital =
[_all_current_assets] - [_all_current_liabilities]