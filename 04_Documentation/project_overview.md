# 🧭 Project Overview — Consolidated Balance Sheet (Power BI)

## 1. Project Summary
This Power BI project delivers a fully functional **Consolidated Balance Sheet** reporting model built from Excel-based data.  
It demonstrates end-to-end financial modeling best practices — from ETL transformations in Power Query to audit controls and financial analytics using DAX.

---

## 2. Objectives
- Automate the generation of a **Balance Sheet** from structured accounting data.  
- Establish a **clean and auditable data model** linking Journal Entries, Master Ledger, and Mapping Order.  
- Provide a **professional matrix visual** with proper grouping and hierarchical display.  
- Develop **core financial ratios** for liquidity, leverage, and capital structure assessment.  
- Integrate **audit and control measures** to ensure financial data integrity.  

---

## 3. Project Architecture
**Source:**  
Excel workbook containing:
- `_JournalEntries`
- `_MasterLedger`
- `_MappingOrder`

**ETL Layer (Power Query):**
- Date standardization  
- Merge and relationship alignment  
- Hierarchical mapping for Balance Sheet layout

**Model Layer:**
- Fact and dimension relationships  
- Standardized DAX measure layer  
- Calculation groups (if used)

**Report Layer:**
- Consolidated Balance Sheet Matrix  
- Key Financial Ratios  
- Data Integrity Dashboard  

**Analytics Layer:**
- Financial ratios (current, quick, debt, equity)  
- Audit checks (balance validation, mapping, sign integrity)  

---

## 4. Tools & Environment
| Component | Version | Purpose |
|------------|----------|----------|
| Power BI Desktop | Latest (as of 2025) | Data modeling & visualization |
| Excel | Source data and testing | Data source |
| GitHub | Version control | Repository hosting |
| DAX | Calculation layer | Financial logic |

---

## 5. Key Files
| Folder | Description |
|--------|--------------|
| `/00_Data/` | Raw and prepared source data |
| `/01_PowerQuery/` | Query transformation scripts |
| `/02_Model/` | DAX logic and model diagram |
| `/03_Reports/` | Final Power BI report and visuals |
| `/04_Documentation/` | Project documentation and change logs |

---

## 6. Deliverables
- Power BI `.pbix` file with all transformations and visuals.  
- Documentation of ETL, model, and analytics logic.  
- GitHub repository structure for transparency and reproducibility.  

---

## 7. Ownership
**Author:** Anthony Navarro Sanchez  
**Roles:** Accountant · Controller · Data Scientist · Business Analyst  
**Purpose:** Internal development and demonstration of financial analytics design in Power BI.  
