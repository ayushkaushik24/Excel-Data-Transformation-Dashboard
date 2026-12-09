# 📊 Excel Data Transformation, Cleaning & Business Performance Dashboard

An end-to-end Excel data analytics project completed under the **AI Data Sprint (Bharat Cares × IBM SkillsBuild)**, transforming a raw 1,013-record employee and sales dataset into a clean, validated dataset and executive KPI dashboard.

## 🖼️ Dashboard Previews
![Dashboard Preview 1](dashboard_preview.png1.png)
![Dashboard Preview 2](dashboard_preview.png2.png)
## 🛠️ Project Workflow

### 1. Data Cleaning
- **Duplicate Removal:** Removed 13 duplicate `Employee ID` records, retaining **1,000 unique employees**.
- **Missing Value Audit:** Checked blank cells across text and numeric fields.
- **Standardization:** Formatted `Date of Joining` to `DD-MM-YYYY`, standardized names with `=PROPER()`, and verified email validity.

### 2. Data Transformation & Lookup
- **Calculated Columns:** Built `Total Sales` (`=SUM(I2:L2)`) and `Total Compensation` (`=H2+(H2*(M2/100))`).
- **Flash Fill (`Ctrl + E`):** Split full names into `First Name` and `Last Name`.
- **Dynamic Lookup (`Employee Details` tab):** Created a Data Validation dropdown of Employee IDs paired with `IFERROR(VLOOKUP(...))` to fetch Name, Department, Total Sales, Performance Rating, and Loan Amount.

### 3. Data Analysis, Functions & Validation
- **Pivot Tables & Charts:** Analyzed Average Salary by Department, Total Sales by Region (Bar Chart), Department Workforce Share (Pie Chart), and Performance Rating by Age (Line Chart).
- **Logical & Statistical Functions:** Categorized performance using `=IF(N2>4.5, "Excellent", "Needs Improvement")` alongside `COUNT`, `COUNTA`, `MEDIAN`, `MODE`, and `STDEV`.
- **Data Validation:** Added list dropdowns for `Department` and `Region`, and enforced numeric limits on `Performance Rating` (1–5) and `Age` (18–65).

## 📈 Key Insights
- **Top Performing Region:** Chandigarh (~13.04M in total sales)
- **Lowest Performing Region:** Surat (~8.40M in total sales)
- **Overall Metrics:** 1,000 unique employees | 218.8M Total Sales | 3.76 / 5 Avg Performance Rating

## 📁 Repository Contents
- `Ayush_Kaushik_Excel_Assignment.xlsx` — Complete multi-sheet Excel workbook (Cleaned Data, Employee Details, Pivot Tables, Charts, Summary Functions, Dashboard, and Summary Report).
- `dashboard_preview_1.png` — Visual preview 1 of the Business Performance Dashboard.
- `dashboard_preview_2.png` — Visual preview 2 of the Business Performance Dashboard.
