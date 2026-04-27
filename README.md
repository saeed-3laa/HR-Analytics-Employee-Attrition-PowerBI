# HR Analytics: Employee Attrition Dashboard 

**Interactive Power BI Dashboard** analyzing employee turnover using the IBM HR Analytics Employee Attrition Dataset.

![Dashboard Overview](screenshots/page1-overview.png)

## 📋 Project Overview

This dashboard tells a comprehensive data-driven story about **employee attrition** in a mid-sized tech company. It highlights the high voluntary turnover rate of **16.12%** (237 employees annually), resulting in an estimated **$2.33 million** in replacement costs.

The analysis covers **five interconnected pages** that transform raw data into clear, actionable business insights to help HR reduce turnover and save costs.

##  Business Problem
- Attrition rate: **16.12%** (significantly above the 12% industry benchmark)
- Major impact in **Sales** department (30.68% attrition rate)
- High cost in onboarding failures, burnout, and compensation gaps

##  Technologies Used
- **Power BI Desktop**
- **DAX** (for calculated measures like replacement cost)
- Advanced Visualizations (Donut, Gauge, Treemap, Decomposition Tree, Scatter plots, etc.)
- Interactive Slicers and Filters
- Data Modeling & Relationships

##  Dashboard Pages

### Page 1: Overview – The Attrition Storm
![Page 1 Overview](screenshots/page1-overview.png)

- Key KPIs (Total Employees, Attrition Count & Rate)
- Attrition Count by Department (Donut Chart)
- Attrition Trend by Years at Company (Line Chart)
- Cost Breakdown by Department (Bar Chart)
- Attrition Rate vs. Industry Target (Gauge Chart)

### Page 2: Demographics – High-Risk Groups
![Page 2 Demographics](screenshots/page2-demographics.png)

- Attrition Rate by Job Role
- Age Analysis (Scatter Plot)
- Attrition by Education Field & Marital Status (Stacked Bar)
- Top Risk Profiles (Treemap)

### Page 3: Work Environment – Pain Points
![Page 3 Work Environment](screenshots/page3-work-environment.png)

- Attrition Rate by OverTime & Business Travel
- Attrition by OverTime (Pie Chart)
- Job Satisfaction vs. Work-Life Balance Matrix
- Average Scores Comparison

### Page 4: Compensation & Career – Motivation Drivers
![Page 4 Compensation](screenshots/page4-compensation.png)

- Years at Company by Stock Option Level (Stacked Area)
- Age vs. Monthly Income (Scatter Plot)
- Attrition Rate by Job Level
- Monthly Income Distribution (Histogram)

### Page 5: Action Plan & Insights
![Decomposition Tree](screenshots/decomposition-tree.png)

Decomposition Tree showing the highest risk path: **Male → Single → Sales → Sales Representative → Marketing** (60% attrition).

##  Key Insights

- **Sales Representatives** have the highest attrition rate at **39.76%**
- Young employees (under 30) and single employees are at significantly higher risk
- Overtime increases attrition by **2.5x**
- Low stock options and low income strongly correlate with higher turnover
- **Sales** department accounts for ~41% of total replacement costs ($0.96M)

##  Recommendations (Prioritized by ROI)

1. **Targeted Onboarding Program** for high-risk profiles (Young Male Sales Reps)
2. **Overtime & Travel Policy Reform** (Cap overtime + support remote work)
3. **Compensation Enhancements** – Increase stock options and entry-level salary
4. **Quarterly Satisfaction Monitoring** tied to dashboard hotspots

**Projected Impact**: Reduce attrition to **12%** within 12 months → Potential savings of **~$500K annually**.

##  How to Use

1. Download the `.pbix` file
2. Open it with **Power BI Desktop**
3. Interact with slicers (Department, Gender, Attrition, etc.)

## 📂 Files Included

- `HR_Employee_Attrition_Dashboard.pbix` → Main interactive dashboard
- `WA_Fn-UseC_-HR-Employee-Attrition.csv` → Raw dataset
- `Report.pdf` → Full project report
- `screenshots/` → High-quality images of all dashboard pages


---

⭐ **If you like this project, feel free to give it a star!**

Any questions or feedback? Feel free to open an issue or contact me.
