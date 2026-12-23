# HR Analytics Dashboard (Excel + Power BI)

Why do some employees leave while others stay? This data can't fully answer that, but it can show **where** attrition is higher. I built this project to explore those patterns, first in Excel and then in Power BI.

> **A note on the data:** this is IBM's **fictional** HR sample dataset. None of these people are real.

![Workforce Overview](images/page1_overview.png)

## Questions I set out to answer

1. How many employees are there, and what share of them left?
2. How does attrition differ by department and job role?
3. How does it differ by age and time at the company?
4. Do people who work overtime leave more often?
5. How does attrition vary with job satisfaction and work-life balance?
6. How does monthly income compare across roles, and between leavers and stayers?

## What I found

Out of **1,470 employees, 237 left**, an attrition rate of **16.12%**.

- **Overtime stands out.** 30.5% of employees working overtime left, compared with 10.4% of those who didn't.
- **Early years matter.** Attrition was 34.9% for people with 0-1 years at the company and 10.4% for those with 10 or more.
- **Younger employees left more often.** The under-25 group had a 39.2% rate, though it is a small group (97 people).
- **Sales Representatives had the highest rate of any role**, at 39.8% (33 of 83).
- **By department**, Sales was highest (20.6%), then Human Resources (19.0%) and Research & Development (13.8%).
- **Leavers earned less overall.** Median monthly income was $3,202 for leavers and $5,204 for stayers. This gap does not hold in every job role, and role and seniority are likely part of it.
- **Satisfaction and balance:** attrition was higher among people reporting low job satisfaction (22.8%) or bad work-life balance (31.3%, a group of only 80).

These are **associations, not causes**. For example, the data does not show that overtime makes people leave.

## Dashboard pages

**1. Workforce Overview:** headcount, attrition and income.

**2. Attrition Breakdown:** age band, tenure band, department and job role.

![Attrition Breakdown](images/page2_breakdown.png)

**3. Attrition Factors:** overtime, business travel, job satisfaction and work-life balance.

![Attrition Factors](images/page3_factors.png)

All three pages can be filtered by gender, department and job role.

## How I built it

**Excel**
- Kept the original data untouched in `Raw_Data` and worked in `Clean_Data`.
- Checked for duplicate employee numbers (none found).
- Removed three columns that never change: `EmployeeCount`, `Over18` and `StandardHours`.
- Added age and tenure bands.
- Used `COUNTIFS`, `AVERAGEIFS`, `IF`, `XLOOKUP`, PivotTables, PivotCharts and slicers.

**Power BI**
- Wrote DAX measures for headcount, attrition and income (see `dax_measures.txt`).
- Added sort columns so the bands appear in the right order.
- Turned codes into readable labels.

## Bands

| Band | Groups |
|---|---|
| Age | Under 25, 25-34, 35-44, 45-54, 55+ |
| Years at company | 0-1, 2-4, 5-9, 10+ |

## Limitations

- The data is fictional, so the results say nothing about any real company.
- It is a single snapshot with no dates, so there are no trends over time.
- Some groups have fewer than 30 leavers, and filtering makes groups smaller still.
- `MonthlyIncome` has no stated currency here; I have shown it as USD.
- These results should not be used to make hiring or firing decisions, especially based on age, gender or marital status.

## Files

| File | What it is |
|---|---|
| `HR_Analytics.xlsx` | Excel analysis and dashboard |
| `HR_Analytics.pbix` | Power BI report |
| `dax_measures.txt` | DAX formulas |
| `images/` | Dashboard screenshots |

To open the project, you need Excel 365 and Power BI Desktop.

## Data source

[IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) on Kaggle.

License: see the License section on the Kaggle page.License: Database under the [Open Database License (ODbL) v1.0](https://opendatacommons.org/licenses/odbl/1-0/), contents under the [Database Contents License (DbCL) v1.0](https://opendatacommons.org/licenses/dbcl/1-0/).







