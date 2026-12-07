# HR Attrition Analysis | Microsoft Fabric & Power BI
 
An end-to-end analytics project built in Microsoft Fabric that answers one question: **why are employees leaving?**
 
The project covers the full lifecycle: data ingestion and cleaning, storage in a Lakehouse, semantic modeling, DAX measures, a two-page Power BI report, and business recommendations.
 
![Overview page](images/overview.jpeg)
![Deep Dive page](images/deep_dive.jpeg)
 
---
 
## Table of contents
 
- [Business problem](#business-problem)
- [Architecture](#architecture)
- [Data](#data)
- [Data engineering](#data-engineering)
- [Data model and DAX](#data-model-and-dax)
- [Report design](#report-design)
- [Key insights](#key-insights)
- [Recommendations](#recommendations)
- [Tools](#tools)
- [Repository structure](#repository-structure)
- [Limitations and next steps](#limitations-and-next-steps)
 
---
 
## Business problem
 
Employee attrition is expensive: it drives recruitment and training costs and disrupts teams. HR leaders need to know **where** attrition is concentrated and **which factors** are associated with it, so they can act on it.
 
This project builds a self-service dashboard that lets stakeholders explore attrition by department, job role, salary band, age group, gender, education field, marital status, business travel and overtime.
 
## Architecture
 
```
Source CSV  →  Dataflow Gen2  →  Lakehouse  →  Semantic model  →  Power BI report  →  Workspace app
              (Power Query)      (lh_HR)       (Hr semantic)      (HR Attrition Analysis)
```
 
| Layer | Fabric item | Purpose |
|---|---|---|
| Workspace | `ws_HR` | Single workspace holding all project items |
| Ingestion and transformation | Dataflow Gen2 `Df_HR` | Load and clean the raw data, create derived columns |
| Storage | Lakehouse `lh_HR` | Stores the cleaned `hr_employees` table (`dbo` schema) |
| Modeling | Semantic model `Hr semantic` | Reporting layer with DAX measures |
| Reporting | Report `HR Attrition Analysis` | Two-page interactive dashboard, published as a workspace app |
 
![Fabric workspace](images/workspace.jpeg)
 
## Data
 
- **Source:** IBM HR Analytics Employee Attrition dataset (public sample data), included in [`data/`](data/hr_emp_attrition_data.csv)
- **Size:** 1,470 employees, 37 columns after transformation (including two engineered columns)
- **Key fields:** Age, Attrition, BusinessTravel, Department, EducationField, Gender, JobRole, MaritalStatus, MonthlyIncome, OverTime, YearsAtCompany, plus the engineered `Salary Band` and `Age Group`
 
## Data engineering
 
Transformations were built in **Dataflow Gen2** using Power Query:
 
1. **Source:** loaded the raw CSV
2. **Promoted headers** so the first row becomes column names
3. **Changed data types** for numeric and text columns
4. **Inserted conditional columns:**
   - `Salary Band`: Under 3k, 3k to 6k, 6k to 10k, Above 10k
   - `Age Group`: 18 to 25, 26 to 35, 36 to 45, and over 45 (labeled "45 to 60" in the report)
5. **Set data destination** to the Lakehouse, writing the output to `dbo.hr_employees`
 
![Dataflow Gen2 in Power Query](images/dataflow.jpeg)
 
![Lakehouse table](images/lakehouse.jpeg)
 
## Data model and DAX
 
The semantic model `Hr semantic` sits on top of the `hr_employees` Lakehouse table. DAX measures power the KPI cards and the attrition-rate visuals.
 
![Semantic model](images/semantic_model.jpeg)
 
| Measure | Purpose |
|---|---|
| `Headcount` | Total number of employees |
| `Employees Left` | Employees with Attrition = "Yes" |
| `Employees Stayed` | Employees with Attrition = "No" |
| `Attrition Rate` | Employees who left as a share of total headcount |
| `Avg Monthly Income` | Average monthly income |
| `Avg Tenure of Leavers` | Average years at company for employees who left |
 
```dax
Headcount = COUNTROWS(hr_employees)
```
 
```dax
Employees Left =
CALCULATE(
    COUNTROWS(hr_employees),
    hr_employees[Attrition] = "Yes"
)
```
 
```dax
Employees Stayed =
CALCULATE(
    COUNTROWS(hr_employees),
    hr_employees[Attrition] = "No"
)
```
 
```dax
Attrition Rate =
DIVIDE(
    CALCULATE(
        COUNTROWS(hr_employees),
        hr_employees[Attrition] = "Yes"
    ),
    COUNTROWS(hr_employees)
)
```
 
```dax
Avg Monthly Income = AVERAGE(hr_employees[MonthlyIncome])
```
 
```dax
Avg Tenure of Leavers =
CALCULATE(
    AVERAGE(hr_employees[YearsAtCompany]),
    hr_employees[Attrition] = "Yes"
)
```
 
Because the measures use `CALCULATE` with filter context, they respond to the slicers and to every visual's grouping (department, job role, salary band, age group and so on). That is how a single `Attrition Rate` measure drives all of the breakdown charts and tables.
 
## Report design
 
### Overview page
- **KPI cards:** attrition rate (16.1%), employees left (237), total headcount (1,470), average monthly income (6,503), average tenure of leavers (5.1), and a stayed vs left breakdown
- **Attrition by Department:** bar chart with conditional colors
- **Attrition Decomposition:** decomposition tree to drill from Department to Job Role to Salary Band
- **Job role table:** headcount, employees left and attrition rate with data bars
- **Salary band table:** conditional formatting to highlight high-risk bands
 
### Deep Dive page
- Attrition by age group, gender and education field
- Attrition by marital status, business travel and overtime
 
### Interactivity
- Slicers for **Department**, **Gender** and **Salary Band**
- Page navigation buttons between Overview and Deep Dive
- "Clear all slicers" reset
- Published as a Fabric workspace app
 
## Key insights
 
Overall attrition is **16.1%** (237 of 1,470 employees), above the 10 to 15% industry benchmark referenced in the report.
 
| Factor | Highest-risk segment | Lowest-risk segment |
|---|---|---|
| Department | Sales: **20.6%** | Research & Development: 13.8% |
| Job role | Sales Representative: **39.8%** | Research Director: 2.5% |
| Salary band | Under 3k: **28.6%** | Above 10k: 8.9% |
| Age group | 18 to 25: **35.8%** | 36 to 45: 9.2% |
| Overtime | Yes: **30.5%** | No: 10.4% |
| Business travel | Travel Frequently: **24.9%** | Non-Travel: 8.0% |
| Marital status | Single: **25.5%** | Divorced: 10.1% |
| Education field | Human Resources: **25.9%** | Other: 13.4% |
| Gender | Male: 17.0% | Female: 14.8% |
 
**Main takeaway:** the strongest attrition signals are workload (overtime, travel), pay and career stage (young, low-income employees in sales roles). Gender shows a much smaller gap. Most of these factors are things an organization can change.
 
> These are observed associations in a descriptive dashboard, not causal findings.
 
## Recommendations
 
1. **Review compensation** for the Under 3k band and for Sales Representatives
2. **Reduce overtime** and monitor teams with consistently high overtime
3. **Build onboarding and mentoring** programs for employees under 25
4. **Revisit travel requirements** for roles with frequent travel
5. **Run stay interviews** in Sales and Human Resources, the departments with the highest attrition
 
## Tools
 
Microsoft Fabric · Dataflow Gen2 · Power Query · Lakehouse · Power BI · DAX · Data Modeling · Data Visualization
 
## Repository structure
 
```
├── README.md
├── images/
│   ├── overview.jpeg
│   ├── deep_dive.jpeg
│   ├── workspace.jpeg
│   ├── lakehouse.jpeg
│   ├── dataflow.jpeg
│   └── semantic_model.jpeg
├── report/
│   └── HR_Attrition_Analysis.pdf
└── data/
    └── hr_emp_attrition_data.csv
```
 
## Limitations and next steps
 
- The dataset is synthetic sample data, so findings illustrate the method rather than a real organization
- The analysis is descriptive. A logistic regression or gradient-boosted model could estimate attrition risk per employee
- Possible additions: row-level security by department, scheduled refresh, and an employee risk-score page
 
## Author
 
**Nikita Poraiyar** · [LinkedIn](https://www.linkedin.com/in/nikita-poraiyar-35029622a/) · [GitHub](https://github.com/NikitaPoraiyar)
 
*Dataset: IBM HR Analytics Employee Attrition & Performance (public sample data).*
 
