# 🧾 Power BI Balance Sheet – Financial Reporting Project

## Overview
This project delivers a **dynamic, auditable Balance Sheet** in **Power BI**, designed for internal financial analysis and executive reporting.  
It integrates **data modeling, DAX-based financial ratios, and automated audit measures** to ensure both accuracy and transparency across all financial layers.

---

## 🎯 Objectives
- Develop a fully automated **Balance Sheet** in Power BI.
- Implement **audit checks** to validate data integrity.
- Compute and visualize **key financial ratios** dynamically.
- Provide a **replicable data model** and documentation for scalability.

---

## 📂 Project Structure

Balance_Sheet_PowerBI_Project/
│
├── 📄 README.md
├── 📄 LICENSE
├── 📄 .gitignore
│
├── 📁 00_Data/
│ ├── Source_Data.xlsx
│
├── 📁 01_PowerQuery/
│ ├── Queries_Scripts.txt
│
├── 📁 02_Model/
│ ├── Data_Model_Schema.png
│ ├── DAX_Measures.md
│
├── 📁 03_Reports/
│ ├── Balance_Sheet.pbix
│ ├── Financial_Ratios.png
│ ├── Matrix_Layout.png
│ └── Report_Design_Notes.md
│
└── 📁 04_Documentation/
├── Project_Overview.md
├── How_to_Use.md


---

## 🧠 Core Components

### **1. Power Query (Data Preparation)**
- Transformed journal entries for consistent date formatting.
- Merged source tables (_JournalEntries_, _MasterLedger_, _MappingOrder_) for a unified financial dataset.
- Established the foundation for calendar-based time intelligence.

### **2. Data Model**
- Created relationships across Ledger, Mapping, and Calendar tables.
- Defined key measures for balances and subledger aggregation.
- Structured for modularity and future expansion.

### **3. Analytics Layer**
- **Financial Ratios:** Liquidity, leverage, and solvency indicators.
- **Audit Checks:** Automated validations for balance equality, data consistency, and mapping completeness.
- **Supporting Measures:** Intermediate DAX used for layered calculations.

### **4. Reporting Layer**
- Main visual: Consolidated Balance Sheet matrix.
- Supplementary visuals:  
  - KPI cards for core financial ratios  
  - Trend charts for key balance movements  
  - Audit status dashboard with traffic light indicators

---

## ⚙️ How to Use
1. Open `Balance_Sheet.pbix` in Power BI Desktop.
2. Update source file paths in **Power Query parameters** (if dynamic paths were used).
3. Refresh the model to load all data.
4. Review audit dashboard first to confirm data integrity.
5. Navigate through Balance Sheet and Ratio visuals.

---

## 📊 Key Financial Ratios
| Metric | Formula | Purpose |
|--------|----------|----------|
| **Current Ratio** | Current Assets / Current Liabilities | Liquidity position |
| **Quick Ratio** | (Current Assets – Inventory) / Current Liabilities | Immediate liquidity |
| **Debt Ratio** | Total Liabilities / Total Assets | Financial leverage |
| **Debt to Equity** | Total Liabilities / Equity | Capital structure health |
| **Working Capital** | Current Assets – Current Liabilities | Short-term solvency |

---

## 🧾 License
This project is released under the MIT License.  
Feel free to use and adapt for educational or internal reporting purposes.

---

## 👨‍💻 Author
**Anthony Navarro Sanchez**  
Accountant | Controller | Data Scientist | Business Professional  
📧 [jusueants1415@gmail.com]  
💼 [https://www.linkedin.com/in/navarro-anthony]

---

## ⭐ Feedback & Contributions
Pull requests are welcome.  
If you find value in this project, please consider giving it a ⭐ on GitHub.

---

