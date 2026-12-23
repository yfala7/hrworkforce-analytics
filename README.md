# HR Workforce Analytics Dashboard

A four-page Power BI dashboard that examines workforce composition, employee attrition, salary, satisfaction and performance, to help HR teams see where and why employees leave.

## Dashboard pages

### 1. Executive Overview
Headline KPIs (employee counts, attrition, retention, average income), with breakdowns by department, gender, job role, age group and job level.

![Executive Overview](screenshots/01-executive-overview.png)

### 2. Attrition Analysis
Attrition by department, age group, job role, tenure, overtime, distance from home, business travel and marital status.

![Attrition Analysis](screenshots/02-attrition.png)

### 3. Salary, Job Satisfaction & Engagement
Average and median income, satisfaction and work-life balance scores, and a comparison of salaries for employees who stayed and left.

![Salary and Satisfaction](screenshots/03-salary-satisfaction.png)

### 4. Performance & Productivity
Performance ratings by job level, department, job role, tenure and training frequency.

![Performance Analysis](screenshots/04-performance.png)

## Key metrics

| Metric | Value |
|---|---|
| Employees who left | 237 |
| Attrition rate | 16% |
| Retention rate | 84% |
| Average monthly income | 6.50K |
| Median monthly income | 4.92K |
| Average tenure of leavers | 5.13 years |
| Average performance rating | 3.15 |
| Training sessions per employee | 2.80 |

## Key insights

- **Early tenure is the riskiest period.** Attrition is about 30% for employees with 0–2 years at the company.
- **Younger employees leave more.** The under-25 group has the highest attrition rate, about 36–39%.
- **Overtime is linked to attrition.** The rate is about 31% with overtime and 10% without. 127 of the 237 leavers worked overtime.
- **Some roles need attention.** Sales Representatives have the highest rate (about 40%), while Laboratory Technicians are highlighted for attrition by job role.
- **Sales has the highest departmental rate** (about 21%), although Research & Development loses the most people.
- **Lower pay coincides with more exits.** The low salary band accounts for 137 of the 237 leavers.
- **Frequent travellers leave more**, at about 25% compared with 8% for non-travellers.
- **Performance ratings vary little** across departments, job roles, job levels and training frequency.

These are associations in the data and do not by themselves show cause.

## Suggested actions

1. Strengthen onboarding and mentoring during the first two years.
2. Review overtime levels and workload.
3. Review pay for lower salary bands.
4. Run retention check-ins for sales and laboratory roles.

## Filters

Depending on the page, you can filter by department, job role, job level, gender, age group, marital status, overtime and education field.

## Tools

- Power BI (data modelling, DAX measures and visualisation)

## How to use

1. Clone or download this repository.
2. Open the `.pbix` file in Power BI Desktop.
3. Use the slicers on each page to explore the data.
