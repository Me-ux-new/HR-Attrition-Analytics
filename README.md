# HR Attrition & Performance Analysis — Power BI Dashboard

An interactive, 4-page Power BI analytics solution built for the **TCS iON Industry Project (45 Hours)** using the IBM HR Analytics Employee Attrition & Performance dataset. This project analyzes workforce turnover drivers, demographic patterns, overtime risk, and pay-for-performance alignment across 1,470 employee records.

**Author:** Bhumika Pravin Surve\
**Platform:** Microsoft Power BI Desktop (`.pbix`)\
**Dataset:** IBM HR Analytics (`WA_Fn-UseC_-HR-Employee-Attrition.csv` — 1,470 rows, 35 columns)

---

## Project Overview & Key Metrics

| Metric | Value |
| :--- | :--- |
| **Total Employees** | `1,470` |
| **Total Leavers** | `237` |
| **Overall Attrition Rate** | `16.12%` |
| **Average Monthly Income** | `$6,502.93` |
| **Average Tenure** | `7.01 years` |
| **Average Promotion Gap** | `2.19 years` |

### Key Insights (Data Stories)

1. **Sales Leads Attrition Rate Despite Highest Pay:** Sales experiences a **20.63%** exit rate (92 of 446 employees) despite leading average pay (`$6,959.17/mo`).
2. **Early-Career Employees Drive Turnover:** The **18–25** age group records a **35.77%** attrition rate (44 of 123), while **26–35** accounts for the highest raw volume (**116 leavers**).
3. **Overtime Triples Exit Risk:** Employees working overtime leave at **30.53%** (127 of 416) compared to **10.44%** (110 of 1,054) for non-overtime staff.
4. **Single Employees Exit at 2× Married Rate:** Single staff leave at **25.53%** (120 of 470) versus **12.48%** for Married and **10.09%** for Divorced employees.
5. **Pay-for-Performance Misalignment:** Top-rated employees (Rating 4, `n=226`) earn an average monthly income of **`$6,313.89`**, slightly below Rating 3 peers (`$6,537.27`).

---

## Dashboard Architecture (4 Pages)

| Page | Purpose | Key Visuals & Controls |
| :--- | :--- | :--- |
| **1. Overview** | Executive snapshot & headline KPIs | Department slicer, navigation buttons, 4 KPI cards, Attrition by Department bar chart, Employee Count by Age Group |
| **2. Demographics** | Workforce turnover segments | 3 KPI cards (Leavers, Avg Age `36.92`, Attrition Rate), Attrition by Marital Status, Gender & Age Group |
| **3. Performance** | Pay vs. rating & training analysis | 3 KPI cards (Rating `3.15`, Income, Training `2.80`), Income vs. Performance scatter plot, Rating Distribution by Dept |
| **4. Employee Details** | Department drill-through roster | Drill-through filter on `Department`, Back button, 4 summary KPIs, row-level employee table |

---

## Core DAX Measures

```dax
Total Employees = COUNTROWS(HR_Data)

Total Leavers = CALCULATE(COUNTROWS(HR_Data), HR_Data[Attrition] = "Yes")

Attrition Rate = DIVIDE([Total Leavers], [Total Employees], 0)

Avg Monthly Income = AVERAGE(HR_Data[MonthlyIncome])

Avg Tenure Years = AVERAGE(HR_Data[YearsAtCompany])

Promotion Gap = AVERAGE(HR_Data[YearsSinceLastPromotion])
```

---

## Testing & Verification Summary

All functional test cases passed with **0 critical or high defects**:

* **TC-01 (Filter Check):** Department slicer dynamically filters KPIs and charts across all pages to Sales (`446` employees, `92` leavers, `20.63%` attrition). — **Pass**
* **TC-02 (Calculation Check):** Verified DAX `Attrition Rate` matches manual CSV calculations (`16.12%` overall, `20.63%` Sales). — **Pass**
* **TC-03 (Drill-Through):** Right-clicking Sales navigates to Page 4 (`Employee Details`) with filtered roster and working Back button. — **Pass**
* **TC-04 (Age Group Column):** Verified all `1,470` rows bucket cleanly into `18-25`, `26-35`, `36-45`, `46-55`, and `56+` with zero blanks. — **Pass**
* **TC-05 (Navigation):** All cross-page navigation buttons route smoothly. — **Pass**

Minor non-blocking UI formatting recommendations (`OBS-01` to `OBS-05`) are documented in `docs/Unit_Test_Results_and_Defect_Log`.

---

## Repository Structure

```text
HR-Attrition-Analytics/
├── dashboard/
│   └── HR_Attrition_Dashboard.pbix
├── data/
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── docs/
│   ├── Design_Document.pdf
│   ├── Unit_Test_Results_and_Defect_Log.pdf
│   └── HR_Attrition_Summary_Report_5Pages.pdf
├── screenshots/
│   ├── page1_overview.png
│   ├── page2_demographics.png
│   ├── page3_performance.png
│   ├── page4_employee_details.png
│   ├── tc01_slicer_sales.png
│   └── tc03_drillthrough_employee_details.png
└── README.md
```

---

## How to Run Locally

1. Clone this repository or download the `.zip` archive.
2. Open `dashboard/HR_Attrition_Dashboard.pbix` in **Microsoft Power BI Desktop**.
3. If prompted for the data source path, click **Transform data → Data source settings → Change Source** and point it to `data/WA_Fn-UseC_-HR-Employee-Attrition.csv`.
4. Click **Close & Apply** to refresh the visuals.

---

## Deliverables Checklist

* \[x\] `HR_Attrition_Dashboard.pbix` (4-page interactive Power BI dashboard)
* \[x\] `WA_Fn-UseC_-HR-Employee-Attrition.csv` (Source dataset)
* \[x\] Design Document (`docs/`)
* \[x\] Unit Test Results & Defect Log (`docs/`)
* \[x\] 5-Page PDF Summary Report (`docs/`)
* \[x\] GitHub `README.md`
* \[ \] Walkthrough Video (record and add link here if applicable)