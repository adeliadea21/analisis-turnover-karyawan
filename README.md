# Employee Turnover Analysis | HR Analytics

**Analyzing Employee Attrition Patterns and Identifying Retention Opportunities**

## 1. Project Overview

Employee turnover is a significant challenge in workforce management. High employee attrition can increase recruitment and training costs, result in the loss of experienced employees, and potentially disrupt organizational productivity.

This project analyzes employee turnover patterns to help identify workforce segments with higher employee exits and provide data-driven insights to support HR retention strategies.

The analysis focuses on employee turnover trends, departmental distribution, job positions, employee tenure, performance scores, demographics, and termination types.

**Main Business Question:**

*What patterns and workforce characteristics are associated with employee turnover, and how can HR use these findings to improve employee retention?*

## 2. Business Objectives

- Analyze employee turnover trends over time.
- Identify departments and job positions contributing the most employee exits.
- Examine the relationship between employee tenure and attrition patterns.
- Explore employee exits across performance scores and demographic groups.
- Analyze termination patterns and employee status.
- Develop actionable recommendations to support employee retention.

## 3. Dataset Overview

The dataset consists of **3,000 employee records and 19 original columns**, covering employee information, employment history, organizational structure, performance, and termination details.

| Dataset Information | Description |
|---|---|
| Total Records | 3,000 rows |
| Original Columns | 19 columns |
| Start Date | Employee hiring date |
| Exit Date | Employee exit date |
| Employee Status | Employment status |
| Business Unit | Organizational business unit |
| Department Type | Employee department |
| Title | Employee job position |
| Performance Score | Employee performance category |
| Termination Type | Type of employee termination |

**Additional calculated columns:**
- `ExitYear`: Extracts the year from ExitDate.
- `EmployeeTenure`: Calculates employee tenure in days.
- `Tenure_Group`: Categorizes employees based on tenure.
- `Exit_Flag`: Identifies employees classified as terminated.

## 4. Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data cleaning and preparation |
| Excel Formulas | Data validation and calculated columns |
| PivotTables | Data aggregation and analysis |
| PivotCharts | Data visualization |
| Excel Slicers | Interactive dashboard filtering |

## 5. Data Cleaning & Preparation

Data cleaning was performed using Microsoft Excel to improve data quality and consistency before analysis.

**Technical procedures:**

**1. Employee Status Validation**

Validated EmployeeStatus against ExitDate using `IF`, `AND`, and `OR` functions. Records with an existing ExitDate but inconsistent Active or Future Start statuses were standardized as Non-active.

Example:

```excel
=IF(AND([@ExitDate]<>"";OR([@EmployeeStatus]="Active";[@EmployeeStatus]="Future Start"));"Non-active";[@EmployeeStatus])
```

**2. Missing Value Handling**

Identified 1,467 missing values in both ExitDate and TerminationDescription.

Missing values in TerminationDescription were retained because the column is only relevant to employees who experienced termination. Missing ExitDate values were also preserved where they represented employees without a recorded exit date.

**3. Whitespace and Hidden Character Cleaning**

Cleaned unnecessary spaces and non-printable characters using:

```excel
=TRIM(CLEAN(SUBSTITUTE(F2;CHAR(160);" ")))
```

This process addressed:
- 2,020 DepartmentType entries with extra whitespace.
- 8 Title entries with extra whitespace.

**4. Creating ExitYear**

Extracted the year from ExitDate for annual turnover analysis.

```excel
=IF(E3="";"";YEAR(E3))
```

**5. Calculating EmployeeTenure**

Calculated employee tenure based on the difference between ExitDate and StartDate.

```excel
=IF(OR(D2="";E2="");"";E2-D2)
```

The resulting tenure values were used for further employee tenure analysis.

## 6. Exploratory Data Analysis (EDA)

The analysis explored employee exits across several dimensions:

| Analysis | Business Question |
|---|---|
| Annual Turnover Trend | How has employee turnover changed over time? |
| Department Analysis | Which departments contribute the most employee exits? |
| Business Unit Analysis | Does employee exit distribution differ across business units? |
| Job Title Analysis | Which job positions have higher employee exits? |
| Gender & Marital Status | How are employee exits distributed across demographic groups? |
| Performance Analysis | Are employee exit patterns different across performance categories? |
| Tenure Analysis | At which stage of employment do employees most frequently leave? |
| Termination Analysis | Which termination categories are most frequently recorded? |

## 7. Key Findings

The analysis identified several important employee turnover patterns.

**1. Increasing Employee Exits**

The number of terminated employees increased over the observation period.

| Year | Employee Exits |
|---|---:|
| 2018 | 4 |
| 2019 | 60 |
| 2020 | 125 |
| 2021 | 261 |
| 2022 | 429 |
| 2023 YTD | 568 |

The 2023 data represents records up to August 6, 2023.

**2. Production Department Dominates Employee Exits**

The Production department contributed 945 out of 1,447 terminated employee records, representing approximately **65.3%** of total terminated employees.

Production Technician I and Production Technician II were the largest contributors by job position.

**3. Early Employee Attrition**

Approximately **47.2% of terminated employees** left within their first year of employment.

This highlights early employee retention as an important area for further HR investigation.

**4. Performance Score Patterns**

Exit shares were relatively similar across performance categories, ranging from approximately 45.2% to 49.6%.

The results suggest that performance score alone does not sufficiently explain employee turnover patterns.

**5. Termination Patterns**

Termination categories showed relatively similar distributions. Further validation of termination definitions and classifications is required before identifying the primary reasons for employee exits.

## 8. Dashboard & Data Visualization

An interactive HR Analytics Dashboard was developed using Microsoft Excel.

The dashboard includes:

**Key Performance Indicators (KPIs):**
- Total Employees
- Terminated Employees
- Annual Turnover Rate
- Early Exit Share

**Visualizations:**
- Annual Employee Turnover Trend
- Employee Exits by Department
- Employee Exits by Business Unit
- Employee Exits by Job Title
- Employee Exits by Gender and Marital Status
- Employee Exits by Performance Score
- Employee Exits by Tenure Group
- Employee Exits by Termination Type

**Interactive Slicers:**
- Exit Year
- Department
- Business Unit
- Job Title
- Gender
- Performance Score
- Termination Type
- Tenure Group

## 9. Business Insights & HR Recommendations

Based on the findings, the following recommendations are proposed:

**1. Strengthen Production Employee Retention**

Prioritize investigations into workload, working conditions, shift schedules, compensation, and supervisor support within the Production department.

**2. Improve Early Employee Retention**

Evaluate recruitment quality, onboarding processes, initial training, mentoring, and employee adaptation during the first year of employment.

**3. Enhance Exit Interview Processes**

Implement standardized exit interviews to better understand why employees leave and identify recurring departure patterns.

**4. Evaluate Career Development & Compensation**

Review salary competitiveness, promotion opportunities, and employee development programs to identify potential retention challenges.

**5. Implement Continuous Turnover Monitoring**

Monitor employee turnover regularly across departments, job positions, and tenure groups to identify emerging retention issues.

## 10. Limitations

- The dataset does not contain salary, employee satisfaction, engagement, overtime, or promotion history, limiting the investigation of potential turnover drivers.
- TerminationDescription contains text that requires further validation before it can be used to identify actual departure reasons.
- EmployeeStatus and ExitDate inconsistencies require careful validation.
- Leave of Absence records must be distinguished from actual employment termination.
- 2023 represents year-to-date data through August 6, 2023.
- The analysis identifies associations and patterns, not proven causal relationships.

## 11. Conclusion

The analysis highlights two important areas for HR to prioritize: employee retention within the Production department and early attrition during the first year of employment.

By strengthening onboarding, evaluating workplace conditions, improving employee support, and implementing structured exit interviews, HR can develop more targeted and evidence-based retention strategies.

This project demonstrates how data cleaning, exploratory analysis, and visualization can transform employee records into meaningful business insights.

---

**Project Author:** Adelia Ekarle  
**Project:** Employee Turnover Analysis | HR Analytics  
**Tools:** Microsoft Excel

**GitHub Repository:**  
https://github.com/adeliadea21/analisis-turnover-karyawan
