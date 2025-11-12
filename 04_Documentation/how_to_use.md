# ⚙️ How to Use — Consolidated Balance Sheet Power BI Report

## 1. Requirements
Before opening the project:
- Install **Power BI Desktop (latest version)**.  
- Enable access to the **Excel data source** located in `/00_Data/Source_Data.xlsx`.

---

## 2. Opening the File
1. Clone or download the repository.  
2. Open `/03_Reports/Balance_Sheet.pbix` in Power BI Desktop.  
3. If prompted for the data source path, update the Excel connection:
   - Go to **Transform Data → Data Source Settings → Change Source**.  
   - Browse to `/00_Data/Source_Data.xlsx`.  
4. Refresh the data (`Ctrl + R` or “Refresh” button).

---

## 3. Navigating the Report
### 📊 **Tabs Overview**
| Tab | Description |
|------|--------------|
| **Balance Sheet** | Hierarchical matrix view by level 1–3 mappings. |
| **Key Ratios** | Visual KPIs (liquidity, leverage, solvency). |
| **Audit Checks** | Data integrity metrics and validation dashboard. |

---

## 4. Interaction Guide
- Use the **Date Slicer** to filter by reporting period.  
- Hover over KPIs to view **tooltips with ratio formulas**.  
- Drill up/down in the Balance Sheet matrix to explore account levels.  
- Audit tab automatically updates status flags upon refresh.

---

## 5. Refreshing Data
To refresh monthly or quarterly:
1. Replace the Excel source with updated balances or journals.  
2. Maintain consistent column headers (`AccountID`, `Subledger`, `Balance`, etc.).  
3. Refresh Power BI.  
4. Check the **Audit Dashboard** for validation results.  
   - Green ✅ = Passed checks  
   - Red 🔴 = Issue detected

---

## 6. Extending the Model
- Add new ratios to `/04_Analytics_Layer/Financial_Ratios.md`.  
- Update mapping structure in `_MappingOrder` for new accounts.  
- Use the DAX template pattern from `/02_Model/DAX_Measures.md` for new measures.  
- Document all new additions in `/05_Documentation/Update_Log.md`.

---

## 7. Publishing to Power BI Service (Optional)
1. Publish the report from Power BI Desktop.  
2. Configure a dataset refresh schedule if using shared Excel data.  
3. Ensure audit and validation visuals are visible to maintain governance integrity.

---

## 8. Troubleshooting
| Issue | Cause | Resolution |
|--------|--------|-------------|
| Data not loading | Wrong Excel path | Update source in Power Query |
| Ratios show blanks | Mapping missing | Review `_MappingOrder` |
| Audit check fails | Sign or classification issue | Review category setup |

---

## 9. Support
For any questions or collaboration:
**Author:** Anthony Navarro Sanchez  
**Purpose:** Demonstration of financial modeling best practices in Power BI.
