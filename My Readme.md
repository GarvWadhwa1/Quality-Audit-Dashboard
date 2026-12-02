<img width="1433" height="845" alt="quality_audit_dashboard" src="https://github.com/user-attachments/assets/b26c8a90-76a0-4ffa-adf4-6ebb1f874fcc" />
# Quality Audit Analysis | Power BI & Excel

![Quality Audit Dashboard](screenshots/quality_audit_dashboard.png)

## Project Overview
This project analyzes quality audit data to understand defect levels, fatal errors, sampling coverage, and quality performance across employees, supervisors, auditors, work locations, and months. The data was combined and checked in **Excel**, and the analysis and dashboard were built in **Power BI**.

The Power BI dashboard is designed to help quality teams monitor performance, identify areas that may need further review, and compare audit results across different dimensions.

> Built as a project for **Imarticus Learning** using a practice dataset provided as part of the course.

## Business Questions
- How much of the work is being audited (sampling coverage)?
- What share of audited samples contain defects or fatal errors?
- How does quality differ by employee, supervisor, work location and auditor?
- Are fatal errors rising or falling month by month?

## Dataset
- **Period:** January to August 2020 (244 days)
- **Audit records:** 2,196 (one record per employee per day: 9 employees × 244 days)
- **Employees:** 9
- **Auditors:** 3
- **Supervisors:** 3
- **Work locations:** 4

The source is an Excel workbook with three sheets:

| Sheet | Contents |
|---|---|
| Quality Data | Date, Emp ID, Auditor ID, Total Task, Samples, Defects, Fatal Errors, Emp Name, plus Supervisor, Work Location and Auditor Name added with VLOOKUP (see below) |
| Emp Master | Emp ID, Emp Name, Supervisor, Work Location |
| Auditors | Auditor ID, Auditor Name |

## Data Preparation (Excel)
The audit records and the two lookup sheets were combined into one analysis-ready sheet in Excel:

- **Combined with VLOOKUP:** `Supervisor` and `Work Location` were looked up from `Emp Master` using `Emp ID`, and `Auditor Name` from `Auditors` using `Auditor ID`. Every audit record now carries its employee, supervisor, location and auditor in one row.
- **Checks on the combined sheet:**
  - no missing values in any column
  - no duplicate records (one record per employee per day)
  - no extra spaces in names, supervisors or locations
  - every Emp ID and Auditor ID found a match in its lookup sheet
  - logical consistency: Samples ≤ Total Tasks, Defects ≤ Samples, and Fatal Errors ≤ Defects in every record
- **Data Dictionary sheet:** explains every column and the dashboard measures, with live formulas that reproduce the headline numbers (130,899 tasks, 9,860 samples, 20.12% defect rate, 71.75% Quality Score).

## Key Metrics
| Metric | Result |
|---|---:|
| Total Tasks | 130,899 |
| Total Samples | 9,860 |
| Sampling Rate | 7.53% |
| Total Defects | 1,984 |
| Defect Rate | 20.12% |
| Total Fatal Errors | 801 |
| Fatal Error Rate | 8.12% |
| Quality Score | 71.75% |

### Metric Definitions
- **Sampling Rate:** Samples audited ÷ Total Tasks
- **Defect Rate:** Defects ÷ Samples audited
- **Fatal Error Rate:** Fatal Errors ÷ Samples audited
- **Quality Score:** `(Samples − Defects − Fatal Errors) ÷ Samples`, using the formula provided by the institute

Defects and fatal errors are shown as separate metrics. In every record of this dataset, fatal errors are never higher than defects, so the Quality Score formula gives fatal errors extra weight.

## Dashboard Analysis & Insights

### Overall Quality
The overall Quality Score is **71.75%**. Across 9,860 samples, the dataset records a **20.12% defect rate** and an **8.12% fatal error rate**.

### Monthly Fatal Errors
- **March** has the highest fatal error count at **111**. March also had the most samples (1,291), so its rate (8.60%) is not the highest.
- **January** has the highest fatal error rate at **8.81%**. It had the fewest samples (1,146).
- Monthly fatal error counts stay between **95 and 111**, and monthly rates between **7.76% and 8.81%**, so there is no strong trend.

The count and rate provide different views: monthly counts show volume, while the rate accounts for the number of samples audited.

### Employee Quality
- Employee defect rates range from **18.96% (Dalton Shaw)** to **20.67% (Henrietta O'Connor)**.
- Employee Quality Scores range from **70.17% (Reef Tran)** to **73.35% (Dalton Shaw)**.

The spread is small (about 3 points), so no employee stands out as an extreme result. The dashboard supports employee-level comparison using sample volume and defect rate, helping identify results that may warrant further review.

### Supervisor Quality
- Supervisor Quality Scores range from **71.47% (William)** to **72.30% (Jack)**, with PK at **71.80%**.
- Each supervisor's share of the total quality score follows team size: William (4 employees) **45.81%**, PK (3 employees) **32.35%**, Jack (2 employees) **21.84%**. The shares reflect the number of employees, not better or worse performance.

### Work Location
- **Houston** has the highest location Quality Score at **72.65%**, followed by Los Angeles (72.30%) and New York (71.80%).
- **Chicago** has the lowest at **70.31%**.

These differences indicate where further investigation may be useful; the dashboard does not establish the cause of the variation.

### Auditor Sampling
**Noel** has the highest sampling rate at **7.78%**, followed by **Neha** at **7.45%** and **Karla** at **7.37%**.

Sampling rate reflects the share of total tasks audited. It should be interpreted alongside defect and fatal error rates rather than as a standalone measure of audit quality.

## Power BI Features
- KPI cards for key audit metrics
- Monthly fatal error trend
- Employee quality comparison
- Supervisor Quality Score contribution
- Work location comparison
- Auditor sampling rate comparison
- Interactive slicers (Quarter and Month) and tooltips for additional context

## Tools Used
- Microsoft Power BI
- Power Query for data preparation
- DAX for calculated measures and KPIs
- Microsoft Excel for combining the data (VLOOKUP) and data checks

## Limitations
- The dataset covers January to August 2020 only.
- The analysis describes observed audit results and does not establish root causes.
- Differences between employees, supervisors, locations, or auditors should be interpreted in the context of sample volume and the institute's metric definitions.
- This is a practice dataset, so the findings are not conclusions about a real business.

## Conclusion
The dashboard provides a consolidated view of audit quality, sampling coverage, defects, and fatal errors. It highlights monthly and operational differences that quality teams can investigate further, while keeping the reported metrics aligned with the institute's definitions.

## Repository Structure
```
quality-audit-dashboard/
├── README.md
├── quality_audit_dashboard.pbix
├── data/
│   └── Sample_Data.xlsx        (combined and cleaned data)
└── screenshots/
    └── quality_audit_dashboard.png
```

## Author
**Garv Wadhwa** | [LinkedIn](https://www.linkedin.com/in/garv-wadhwa-data-analyst) | garvwadhwa2005@gmail.com
