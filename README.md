# Employee Attrition Analysis

**HCL Project 10**

An exploratory HR analytics project examining employee attrition in the IBM HR Attrition Dataset. The work combines Python analysis in a Kaggle Notebook, Oracle SQL table and query artifacts, and a Power BI dashboard. The analysis is descriptive; it does not build a predictive model or establish causes of attrition.

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Problem Statement](#2-problem-statement)
3. [Project Objectives](#3-project-objectives)
4. [Dataset Description](#4-dataset-description)
5. [Technology Stack](#5-technology-stack)
6. [Project Directory Structure](#6-project-directory-structure)
7. [Data Cleaning and Preprocessing](#7-data-cleaning-and-preprocessing)
8. [Exploratory Data Analysis (Python)](#8-exploratory-data-analysis-python)
9. [Oracle SQL Database Implementation](#9-oracle-sql-database-implementation)
10. [Power BI Dashboard](#10-power-bi-dashboard)
11. [Key Performance Indicators](#11-key-performance-indicators)
12. [Key Findings and Insights](#12-key-findings-and-insights)
13. [Data Quality Checks](#13-data-quality-checks)
14. [Project Methodology](#14-project-methodology)
15. [How to Run the Project](#15-how-to-run-the-project)
16. [Project Limitations](#16-project-limitations)
17. [Author Information](#17-author-information)

## 🎥 Project Demo

Watch the complete demonstration of the Employee Attrition Analysis project:

[▶ Watch Project Demo](https://drive.google.com/file/d/1sSXYmP6lFV6Fx_vLU7vSIjEEo0-v7WGo/view?usp=sharing)

## 1. Project Overview

This project analyzes the recorded attrition outcome for 1,470 employee records. Python notebook analysis explores attrition across workforce groups, Oracle SQL files define the `EMPLOYEES` table and contain analysis, validation and view statements, and the Power BI file presents interactive dashboard visuals.

The source is a practice dataset. Results describe the records in this dataset and are not findings about employees at HCL or IBM.

## 2. Problem Statement

Employee attrition is important for workforce planning, but overall counts alone do not show how observed attrition differs across employee groups. This project summarizes attrition by department, overtime, tenure, salary group, job role and other attributes so that areas for further review can be identified. Group comparisons are not evidence that any factor caused an employee to leave.

## 3. Project Objectives

- Inspect and prepare the employee dataset for analysis.
- Review missing values, duplicate records, employee identifiers and salary outliers.
- Calculate employee counts and attrition rates for relevant groups.
- Explore group patterns and communicate them through charts and a dashboard.
- Create and analyze an Oracle `EMPLOYEES` table, run data validation queries and define analytical views.
- Present findings with their sample context and limitations.

## 4. Dataset Description

The dataset is the **IBM HR Attrition Dataset**. The original CSV and processed CSV are both present in the project directory.

| Dataset measure | Value |
|---|---:|
| Original records | 1,470 |
| Original columns | 35 |
| Cleaned records | 1,470 |
| Cleaned columns | 37 |
| Employees who left | 237 |
| Employees who stayed | 1,233 |
| Overall attrition rate | 16.12% |

The source file is `data/original/WA_Fn-UseC_-HR-Employee-Attrition.csv`. The processed file is `data/processed/employee_attrition_cleaned.csv`. Monthly income is expressed in dataset units; the source does not specify a currency.

## 5. Technology Stack

| Technology | Role in this project |
|---|---|
| Python | Data preparation and descriptive analysis in the Kaggle Notebook |
| Pandas and NumPy | Tabular data operations and calculations |
| Matplotlib and Seaborn | Notebook charts and visual analysis |
| Oracle SQL | Table definition, analysis queries, validation queries and analytical views |
| Power BI Desktop | Interactive KPI and attrition dashboard |
| Jupyter Notebook | Notebook format used for the Kaggle analysis |

The packages listed in the existing `requirements.txt` are `pandas`, `numpy`, `matplotlib`, `seaborn` and `openpyxl`.

## 6. Project Directory Structure

```text
C:\Employee-Attrition-Analysis\
├── data/
│   ├── original/
│   │   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
│   └── processed/
│       └── employee_attrition_cleaned.csv
├── docs/
│   ├── Employee_Attrition_ER_Diagram.drawio
│   └── Employee_Attrition_ER_Diagram.drawio.png
├── notebooks/
│   └── emplattriana.ipynb
├── powerbi/
│   └── Employee_Attrition_Dashboarddd(final_1).pbix
├── reports/
│   ├── Employee_Attrition_Data_Quality_Report (2).pdf
│   └── Employee_Attrition_Insights_Summary.docx
├── sql/
│   ├── oracle_employee_attrition_analysis.sql
│   ├── oracle_employee_attrition_ddl.sql
│   └── oracle_employee_attrition_views.sql
├── visuals/
│   ├── age_attrition.png
│   ├── department_attrition.png
│   ├── employee_attrition_correlation.png
│   ├── gender_attrition.png
│   ├── overtime_attrition.png
│   ├── salary_attrition.png
│   └── tenure_attrition.png
├── .gitignore
├── requirements.txt
└── README.md
```

The inspected directory contains no standalone `.py` files, SQLite database or SQLite implementation. Python work is in `notebooks/emplattriana.ipynb`. The Power BI dashboard file is present at the path shown above. No missing dashboard deliverable was found.

## 7. Data Cleaning and Preprocessing

The Kaggle Notebook loads the original CSV, checks missing values and duplicates, and creates `df_cleaned` as a copy of the source data. It removes three constant fields from this analytical copy:

- `EmployeeCount`
- `Over18`
- `StandardHours`

It then adds five grouped fields:

- `Tenure_Group`
- `Salary_Group`
- `Age_Group`
- `Current_Role_Group`
- `Promotion_Wait_Group`

The cleaned CSV in `data/processed/` contains 1,470 records and 37 columns. The notebook identifies 114 monthly-income outliers with the IQR rule. These records remain in the dataset; the IQR flag is treated as a review signal, not a reason for automatic deletion.

## 8. Exploratory Data Analysis (Python)

Python analysis is performed in `notebooks/emplattriana.ipynb` using Pandas, NumPy, Matplotlib and Seaborn. The notebook examines overall attrition and group-level counts and rates, including department, gender, overtime, tenure, salary, job role, business travel, age, marital status, education, job level, current-role tenure, promotion wait, work-life balance and satisfaction categories. It also calculates numeric correlations with an encoded attrition flag; these correlations are descriptive and do not establish causation.

Seven PNG charts are present in `visuals/`: age, department, gender, overtime, salary, tenure and a correlation heatmap. The notebook contains additional charting code, but only the seven files listed in the directory tree are included in this project folder.

## 9. Oracle SQL Database Implementation

The checked-in DDL creates the Oracle table **`EMPLOYEES`** with `EmployeeNumber` as its primary key. The table definition includes the original fields and the five derived grouping fields. Oracle SQL was used for database creation, data import through the Oracle SQL upload/import interface, analysis queries, validation queries and views. The import was not performed with SQL*Loader; no SQL*Loader control file is present in the inspected folder.

| File | Contents |
|---|---|
| `sql/oracle_employee_attrition_ddl.sql` | `EMPLOYEES` table definition and constraints |
| `sql/oracle_employee_attrition_analysis.sql` | Department, tenure, salary, gender, overtime and job-role analyses, plus data-quality queries |
| `sql/oracle_employee_attrition_views.sql` | Five analytical views and queries to inspect the created views |

The five views defined in `oracle_employee_attrition_views.sql` are `VW_OVERALL_ATTRITION`, `VW_DEPARTMENT_ATTRITION`, `VW_TENURE_ATTRITION`, `VW_SALARY_ATTRITION` and `VW_JOBROLE_ATTRITION`.

## 10. Power BI Dashboard

The project includes the Power BI Desktop file `powerbi/Employee_Attrition_Dashboarddd(final_1).pbix`. It contains four KPI cards, two slicers (Department and Gender), six attrition chart visuals, and a two-level chart category consistent with the Department-to-Job-Role drill-down. The dashboard covers:

- Department-wise attrition
- Overtime-wise attrition
- Job Role-wise attrition
- Tenure-wise attrition
- Salary-wise attrition

The Power BI file is present. There is no separate dashboard screenshot in the inspected project directory.

## 11. Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Employees | 1,470 |
| Employees Left | 237 |
| Employees Stayed | 1,233 |
| Attrition Rate | 16.12% |

## 12. Key Findings and Insights

The following rates are descriptive summaries of this dataset:

| Analysis group | Attrition rate |
|---|---:|
| Overall | 16.12% |
| Sales department | 20.63% |
| Research and Development department | 13.84% |
| Overtime = Yes | 30.53% |
| Overtime = No | 10.44% |
| Tenure 0-2 years | 29.82% |

The observed rates identify groups that may merit further investigation. They do not show that department, overtime or tenure caused attrition, and they should not be generalized to an actual employer's workforce.

## 13. Data Quality Checks

The project reports these source data checks:

| Check | Result |
|---|---:|
| Missing values | 0 |
| Duplicate records | 0 |
| Unique employee IDs | 1,470 |
| Salary outliers identified with IQR | 114 |

The Oracle SQL files also contain queries for record totals, duplicate IDs, missing employee IDs, missing and invalid attrition values, missing departments, and overall attrition totals and rate. The two reports available in `reports/` are the data-quality PDF and insights summary DOCX.

## 14. Project Methodology

The analysis counts a record as an employee who left when `Attrition` is `Yes`. A group attrition rate is calculated as employees marked `Yes` divided by all employees in that group, multiplied by 100. The notebook compares counts and rates across groups, uses the IQR rule to flag monthly-income observations for review, and visualizes group results. Oracle SQL provides corresponding table, validation, analytical query and view artifacts. These are observational summaries, not causal estimates.

## 15. How to Run the Project

### Python analysis in Kaggle

The Python analysis is in `notebooks/emplattriana.ipynb`. Open or upload this notebook in Kaggle Notebook, attach the IBM HR Attrition Dataset input, and run the notebook cells in order. The notebook currently reads the CSV from this Kaggle input path:

```text
/kaggle/input/datasets/tanishqchoudhary25/jdicjidcjiodjci/WA_Fn-UseC_-HR-Employee-Attrition.csv
```

If the attached dataset is mounted at a different Kaggle path, update the notebook's `pd.read_csv(...)` path to match it. The root `requirements.txt` lists the Python libraries used by the notebook.

### Oracle SQL

Use the Oracle SQL interface to import the CSV, then execute the scripts in this order:

1. `sql/oracle_employee_attrition_ddl.sql`
2. `sql/oracle_employee_attrition_analysis.sql`
3. `sql/oracle_employee_attrition_views.sql`

The import step uses the Oracle SQL upload/import interface. Do not treat the SQL scripts as evidence of a SQL*Loader import.

### Power BI

Open `powerbi/Employee_Attrition_Dashboarddd(final_1).pbix` in Power BI Desktop to inspect the saved dashboard.

## 16. Project Limitations

- The dataset is a static practice dataset and does not provide dates or exit reasons for trend or cause analysis.
- Group-level differences are observational and do not establish causation.
- Salary or monthly-income currency units are not specified in the source.
- The notebook and dashboard describe the available sample and should not be presented as results about HCL or IBM's real employees.
- The folder contains one cleaned CSV but no standalone Python scripts or SQLite database implementation.

## 17. Author Information

**Tanishq Choudhary**  
B.Tech - Computer Science and Engineering (AIML)  
ABES Engineering College
#
