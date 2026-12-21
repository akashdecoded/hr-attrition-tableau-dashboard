# hr-attrition-tableau-dashboard
Interactive Tableau dashboard analyzing employee attrition across 1,470 HR records.
# HR Employee Attrition Dashboard (Tableau)

I built this interactive Tableau dashboard to explore why employees leave using an HR dataset of 1,470 employees (32 columns, no missing values or duplicate rows). You can filter the view by Department, Job Role, Gender, Marital Status, Age Group, and Overtime.

Live Dashboard: [View on Tableau Public](https://public.tableau.com/views/HREmployeeAttritionChurnAnalysisDashboard/HRAttritionAnalysisdashboard?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

![HR Attrition Analysis Dashboard](images/final_dashboard_preview.png)

## Quick Snapshot

- **Total Employees:** 1,470 (1,233 active, 237 left)
- **Overall Attrition Rate:** 16.1%
- **Average Age:** 37 years (range: 18 to 60)
- **Average Tenure:** 7.0 years (range: 0 to 40)

## What Stood Out

- **Overtime is the biggest factor:** Employees working overtime left at **30.5%** (127 of 416) compared to **10.4%** (110 of 1,054) for everyone else. Overtime staff are only **28.3%** of the company, yet they make up **53.6%** of all exits.
- **Early tenure hurts most:** Attrition is **34.9%** in the first year (0-1 years), drops to **18.1%** at 2-4 years, **11.1%** at 5-9 years, and **10.4%** after 10+ years.
- **Younger staff leave more often:** Employees under 25 had **39.2%** attrition (38 of 97), versus **20.2%** for 25-34 and around **10%** for 35-54.
- **Department & role gaps:** Sales had the highest department rate at **20.6%** (92 of 446), followed by HR at **19.0%** (12 of 63) and R&D at **13.8%** (133 of 961). By job role, **Sales Representatives** topped the list at **39.8%** (33 of 83), ahead of Laboratory Technicians (**23.9%**) and Human Resources (**23.1%**).
- **Other demographics:** Single employees left at **25.5%** (versus **12.5%** married and **10.1%** divorced). Male attrition (**17.0%**) was slightly higher than female attrition (**14.8%**).

## Notes & Data Limits

- The **Human Resources** department only has 63 employees (and **Under 25** has 97), so even a few exits shift those percentages a lot.
- Attrition ticks back up to **15.9%** for the **55+** age group (11 of 69 employees), which could reflect retirements rather than job dissatisfaction.
- This is a static historical snapshot with no exit-interview reasons, so these charts show patterns, not direct causes.

## Recommendations

1. Review overtime load and shift distribution first, especially for teams showing high burnout.
2. Focus retention check-ins and career path planning on **Sales Representatives**, **Laboratory Technicians**, and new hires during their first 1-2 years.
3. Gather regular feedback from younger and single employees to understand what drives early exits.

## How the Workbook Is Built

- **Tool:** Tableau (packaged workbook saved as `.twbx` with data included)
- **Calculated fields:**
  - `Attrition Flag`: returns `1` if Attrition = `"Yes"`, else `0`
  - `Attrition Rate`: `SUM([Attrition Flag]) / COUNT([EmployeeNumber])`
  - `Active Employee`: `COUNT([EmployeeNumber]) - SUM([Attrition Flag])`
  - `Age Group` (`Under 25`, `25-34`, `35-44`, `45-54`, `55+`) and `Tenure Group` (`0-1`, `2-4`, `5-9`, `10+`)
- **Files:**
  - `dashboard/HR Employee Attrition & Churn Analysis Dashboard.twbx` — open in Tableau Desktop or Tableau Public
  - `data/HR-Employee-Attrition.xlsx` — raw source dataset

## How to Open Locally

Download `HR Employee Attrition & Churn Analysis Dashboard.twbx` and open it directly in **Tableau Desktop** or **Tableau Public** (free). All data and icons are packed inside the file.
