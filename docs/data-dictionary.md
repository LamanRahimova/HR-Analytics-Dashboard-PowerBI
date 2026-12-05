# Data dictionary: HR Analytics

The report uses two source files in [`data/`](../data). The two files in [`outputs/`](../outputs) were exported from the report.

## `data/HR Analytics Data.csv`

| | |
|---|---|
| **Source** | IBM HR Analytics Employee Attrition & Performance, a fictional dataset created by IBM data scientists ([Kaggle](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset)) |
| **Size** | 1,470 rows × 35 columns, no missing values |
| **Grain** | One row per employee, keyed by `EmployeeNumber` |
| **Format** | Each line is a tab-separated record wrapped in double quotes |

| Column | Description | Values / range |
|---|---|---|
| Age | Age in years | 18 – 60 |
| Attrition | Whether the employee has left | No (1,233), Yes (237) |
| BusinessTravel | How often the employee travels | Non-Travel (150), Travel_Rarely (1,043), Travel_Frequently (277) |
| DailyRate | Daily rate | 102 – 1,499 |
| Department | Department | Human Resources (63), Research & Development (961), Sales (446) |
| DistanceFromHome | Distance between home and work | 1 – 29 |
| Education | Education level | 1 Below College · 2 College · 3 Bachelor · 4 Master · 5 Doctor |
| EducationField | Field of study | Human Resources, Life Sciences, Marketing, Medical, Technical Degree, Other |
| EmployeeCount | Constant | Always 1 |
| EmployeeNumber | Unique employee ID (not sequential) | 1 – 2,068 |
| EnvironmentSatisfaction | Satisfaction with the work environment | 1 Low · 2 Medium · 3 High · 4 Very High |
| Gender | Gender | Female (588), Male (882) |
| HourlyRate | Hourly rate | 30 – 100 |
| JobInvolvement | Job involvement | 1 Low · 2 Medium · 3 High · 4 Very High |
| JobLevel | Job level | 1 (543), 2 (534), 3 (218), 4 (106), 5 (69) |
| JobRole | Job role | 9 roles, from Sales Executive (326) to Human Resources (52) |
| JobSatisfaction | Job satisfaction | 1 Low · 2 Medium · 3 High · 4 Very High |
| MaritalStatus | Marital status | Divorced (327), Married (673), Single (470) |
| MonthlyIncome | Monthly income | 1,009 – 19,999 |
| MonthlyRate | Monthly rate | 2,094 – 26,999 |
| NumCompaniesWorked | Number of companies worked for | 0 – 9 |
| Over18 | Constant | Always Y |
| OverTime | Works overtime | No (1,054), Yes (416) |
| PercentSalaryHike | Last salary increase, % | 11 – 25 |
| PerformanceRating | Performance rating on a 1 Low · 2 Good · 3 Excellent · 4 Outstanding scale | Only 3 (1,244) and 4 (226) occur |
| RelationshipSatisfaction | Satisfaction with work relationships | 1 Low · 2 Medium · 3 High · 4 Very High |
| StandardHours | Constant | Always 80 |
| StockOptionLevel | Stock option level | 0 – 3 |
| TotalWorkingYears | Total years of work experience | 0 – 40 |
| TrainingTimesLastYear | Training sessions attended last year | 0 – 6 |
| WorkLifeBalance | Work-life balance | 1 Bad · 2 Good · 3 Better · 4 Best |
| YearsAtCompany | Years at the company | 0 – 40 |
| YearsInCurrentRole | Years in the current role | 0 – 18 |
| YearsSinceLastPromotion | Years since the last promotion | 0 – 15 |
| YearsWithCurrManager | Years with the current manager | 0 – 17 |

**Columns added in the Power BI model:** `Service year`, `Distance status` and `Job Levels` are groupings built from the source columns and used by the charts on the Home page.

## `data/HR employee data.csv`

A lookup table that adds employee names. Every `EmployeeNumber` matches exactly one row in `HR Analytics Data.csv`.

| Column | Description |
|---|---|
| EmployeeNumber | Employee ID, the key to `HR Analytics Data` (1,470 rows, one-to-one) |
| Emplyee name | Fictional employee name. The column name is spelled this way in the source and in the model. |

## `outputs/`

Employee lists exported from the tables on the report's **Detail** page.

| File | Columns | Rows |
|---|---|---|
| [`employees-due-for-promotion.csv`](../outputs/employees-due-for-promotion.csv) | `Emplyee name`, `Due for promotion` (1) | 72 employees |
| [`retrenchment-flags.csv`](../outputs/retrenchment-flags.csv) | `Emplyee name`, `Will be retrenched` (0 or 1) | 1,470 employees, 117 flagged |

## Data quality notes

- `EmployeeCount`, `Over18` and `StandardHours` have a single value and carry no information.
- `PerformanceRating` only uses two of its four levels, so it separates employees into just two groups.
- The data is fictional, so the findings illustrate the analysis rather than describe a real company.
