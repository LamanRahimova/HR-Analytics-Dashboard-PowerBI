# HR Analytics Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Measures-0078D4?style=flat-square)
![HR Analytics](https://img.shields.io/badge/HR-People%20analytics-6B4FBB?style=flat-square)

A three-page Power BI report that profiles a workforce of 1,470 employees and turns two HR questions into named action lists: **who is overdue for promotion**, and **who is due for retrenchment** after long service.

## Business questions

- What does the workforce look like by gender, length of service, job level and commute distance?
- Which employees are overdue for promotion, and which are due for retrenchment?
- Which departments and job roles carry the most promotion and retrenchment cases?
- How do job satisfaction, overtime and performance ratings look across the workforce?

## Business rules

An employee is **due for promotion** after 10 or more years without one, and is **flagged for retrenchment** after 18 or more years at the company.

| Flag | Rule | Employees |
|---|---|---|
| Due for promotion | `YearsSinceLastPromotion ≥ 10` | 72 (4.9%) |
| Will be retrenched | `YearsAtCompany ≥ 18` | 117 (8.0%) |

Both rules reproduce the employee lists exported from the report exactly. The lists are in [`outputs/`](outputs).

## Key findings

- **72 employees (4.9%) are overdue for promotion**, with 10 to 15 years since their last one.
- **117 employees (8.0%) are flagged for retrenchment**, with 18 to 40 years of service.
- **54 people are on both lists**, so 135 employees in total need a decision from HR.
- **The pressure sits in leadership.** 44 of 102 Managers (43%) and 20 of 80 Research Directors (25%) are flagged for retrenchment. Managers also have the most promotion cases (22), followed by Sales Executives and Healthcare Representatives (16 each).
- **Senior levels dominate both lists.** Job levels 4 and 5 hold 57% of promotion cases and 68% of retrenchment cases, which makes succession planning the main follow-up.
- **By department,** Research & Development has the most cases (47 promotions, 74 retrenchments) because it employs 65% of staff. Human Resources has the highest retrenchment rate (7 of 63, 11%).
- **Engagement signals:** 28% of employees work overtime, and 39% rate their job satisfaction Low or Medium.

## Report pages

Every page has a navigation panel on the left (Home, Action, Detail) and a header with total employees and the gender split.

### 1. Home: workforce overview

- Cards for total employees, male and female headcount, employees due and not due for promotion, and employees on service or flagged for retrenchment, each with its share of the workforce
- Employees by service year (bar chart; the tooltip adds gender and promotion status)
- Employees by job level (column chart)
- Employees by distance status (donut chart)

### 2. Action: where to act

- Retrenchment vs. promotion by department (column chart)
- Employee job satisfaction on a 1–4 scale (column chart)
- Overtime split (pie chart)
- Share of high-rated and low-rated employees (cards)
- Job role table with headcount, promotion cases and retrenchment cases for each role

### 3. Detail: named action lists

- Employees flagged for retrenchment (table)
- Employees due for promotion (table)

Both lists have been exported to [`outputs/`](outputs) for follow-up outside Power BI.

## Data

| File | Contents |
|---|---|
| [`data/HR Analytics Data.csv`](data/HR%20Analytics%20Data.csv) | The [IBM HR Analytics Employee Attrition & Performance](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) dataset, fictional data created by IBM data scientists: 1,470 employees and 35 attributes |
| [`data/HR employee data.csv`](data/HR%20employee%20data.csv) | Fictional employee names, linked by `EmployeeNumber` |

Column definitions and data notes are in the [data dictionary](docs/data-dictionary.md).

## Data model and measures

| Table | Role |
|---|---|
| `HR Analytics Data` | Fact table with one row per employee, plus the derived columns `Service year`, `Distance status` and `Job Levels` |
| `HR employee data` | Name lookup, related one-to-one on `EmployeeNumber` |
| `All Measures` | Measure table holding all report measures |

| Measures | Meaning |
|---|---|
| Total Employees | Headcount |
| Male, Female, % male, % female | Headcount and share by gender |
| Due for promotion, Not due, % due for promotion, % not due | Promotion status, using the rule above |
| Will be retrenched, On service, % will be retrenched, % on service | Retrenchment status, using the rule above |
| % high rated, % low rated | Share of high-rated and low-rated employees |

## Repository structure

```
HR-Analytics-Dashboard-PowerBI/
├── HR Dashboard.pbix                     Power BI report (3 pages, data included)
├── data/
│   ├── HR Analytics Data.csv             Employee attributes (source)
│   └── HR employee data.csv              Employee names (source)
├── outputs/
│   ├── employees-due-for-promotion.csv   Exported list of 72 employees
│   └── retrenchment-flags.csv            Exported flags for all 1,470 employees
├── docs/
│   └── data-dictionary.md                Column definitions and data notes
└── README.md
```

## How to open the report

1. Install [Power BI Desktop](https://learn.microsoft.com/en-us/power-bi/fundamentals/desktop-get-the-desktop). It's free and runs on Windows.
2. Download [`HR Dashboard.pbix`](HR%20Dashboard.pbix) and open it. The data is stored inside the file, so the report works without a refresh.
3. Move between pages with the buttons on the left. In Power BI Desktop, hold **Ctrl** while clicking a button.
4. To refresh from the source files, go to **Home → Transform data → Data source settings**, choose **Change Source** for each source, select the matching file in `data/`, then select **Refresh**.

## Notes

- The data is fictional, so the figures illustrate the method rather than describe a real company.
- The retrenchment flag is a simple tenure rule, not a prediction. In practice it would be combined with performance and succession data before any decision.

## Author

**Laman Rahimova** · [GitHub](https://github.com/LamanRahimova)

Also see my [Financial Analysis Dashboard](https://github.com/LamanRahimova/Financial-Dashboard-PowerBI).
