# 🏢 Big 4 Indian IT Companies — Enterprise Analytics (Power BI)

An end-to-end enterprise analytics project evaluating **workforce strength, project performance, client distribution, revenue, and profitability** across four major Indian IT companies (**TCS, Infosys, Wipro, and HCLTech**). Built using **Power Query** for data cleaning and relational modeling, and **Microsoft Power BI (DAX)** for a **5-page interactive executive dashboard** with Row-Level Security (RLS)[cite: 2, 3, 4, 8].

---

## 📊 Dashboard Preview

### 1. Executive Overview
![Executive Overview](screenshots/01_executive_overview.jpeg)

### 2. Employee Analytics
![Employee Analytics](screenshots/02_employee_analytics.jpeg)

### 3. Project Analytics
![Project Analytics](screenshots/03_project_analytics.jpeg)

### 4. Client Analytics
![Client Analytics](screenshots/04_client_analytics.jpeg)

### 5. Financial Analytics
![Financial Analytics](screenshots/05_financial_analytics.jpeg)

---

## 🎯 Business Objectives & Key Questions Answered
1. **Workforce Strength:** Which company has the highest employee headcount and the highest average salary?[cite: 2]
2. **Project Performance:** Which company manages the largest number of projects and carries the highest project budget?[cite: 2]
3. **Client Distribution:** Which industries contribute the most clients and highest contract values?[cite: 2, 4]
4. **Revenue & Profitability:** Which company generates the highest revenue and leads in profit margin %?[cite: 2]
5. **Headcount vs. Revenue:** Is there a measurable relationship between employee strength and total revenue?[cite: 2]
6. **Overall Leader:** Which company demonstrates the strongest overall business performance across all KPIs?[cite: 2]

---

## 🛠️ Tech Stack & Workflow

### Phase 1: Data Cleaning & Transformation (`Power Query`)
- **Datasets Imported:** `Employees.csv`, `Projects.csv`, `Clients.csv`, `Company_Financials.csv`[cite: 2]
- **Cleaning:** Removed duplicate records, handled missing/null values, standardized company names across all tables, fixed text casing, and converted salary, revenue, profit, budget, contract values, and dates into proper numeric/date formats[cite: 3].
- **Data Quality Audit:** Validated primary/foreign IDs for duplicates or invalid values and created a separate Power Query step to flag records with missing values in key business columns[cite: 3].

### Phase 2: Data Modeling (`Star Schema`)
- Built clean relational joins across **Employees, Projects, Clients, and Company_Financials** using shared keys—avoiding direct fact-to-fact joins[cite: 4].
- Added a dedicated **Company** dimension table and a marked **Date** table for time-based financial analysis[cite: 4].
- Configured cardinality and cross-filter directions to eliminate unnecessary many-to-many relationships[cite: 4].

### Phase 3: Calculated Columns & DAX Measures (`Power BI`)
- **Calculated Columns:**
  - `Employees`: Experience Category, Salary Category (`Low` / `Medium` / `High`), Joining Year, Age Group, Department Classification[cite: 4].
  - `Projects`: Project Budget Category, Project Status Group (`Active` / `Completed` / `Other`), Project Duration Category, Project Year[cite: 4].
  - `Clients`: Industry Category, Contract Value Category, Client Country Group[cite: 4].
  - `Company_Financials`: Financial Year, Quarter, Profitability Category, Revenue Category[cite: 4].
- **Core DAX KPIs:**
  - **Workforce:** Total Employees, Avg/Max/Min Salary[cite: 5].
  - **Projects:** Total Projects, Avg/Total Project Budget[cite: 5].
  - **Clients:** Total Clients, Avg/Total Contract Value[cite: 5].
  - **Financials:** Total/Avg Revenue, Total/Avg Profit[cite: 5].
  - **Performance & Ranking:** Profit Margin %, Revenue per Employee, Profit per Employee, Company Revenue Rank, Company Profit Rank[cite: 5].
  - **Time Intelligence:** Previous Period Revenue, Revenue Growth %, Previous Period Profit, Profit Growth %[cite: 5].

### Phase 4: Advanced Power BI Features & Governance
- **Interactive UX:** Multi-field slicers, custom navigation menu, **Reset Filters** button, **Revenue vs. Profit** bookmarks, **Field Parameters**, and **What-if Parameters** (revenue growth target & salary budget adjustment)[cite: 7].
- **Deep-Dive Analytics:** **Company Details** drill-through page, custom report-page tooltips, and **Visual Calculations** (running total, revenue difference, % of total, ranking)[cite: 7].
- **DAX Query View:** Validated business outputs using `EVALUATE`, `SUMMARIZECOLUMNS`, `FILTER`, and `TOPN` queries.
- **Row-Level Security (RLS):** Configured and tested 4 company-specific roles (`TCS Analyst`, `Infosys Analyst`, `Wipro Analyst`, `HCLTech Analyst`) via **View As**[cite: 8].

---

## 💡 Visuals Included Across Pages
- **KPI Cards** (Employees, Projects, Clients, Revenue, Profit, Profit Margin %)[cite: 6]
- **Clustered Column & Line Charts** (Revenue vs. Profit comparison & trends over time)[cite: 6]
- **Donut & Pie Charts** (Employee distribution & clients by industry)[cite: 6]
- **Treemap, Scatter Plot & Decomposition Tree** (Budgets, headcount-vs-revenue correlation, revenue/profit drivers)[cite: 6]
- **Matrix, Gauge & Top 10 Table** (Conditional formatting, target vs. actual revenue, top projects by budget)[cite: 6]

---

## 📂 Repository Structure
```text
BIG 4 DATA ANALYTICS/
├── data/               # Employees.csv, Projects.csv, Clients.csv, Company_Financials.csv
├── logo/               # Brand logos and dashboard visual assets
├── powerbi/            # Interactive Power BI (.pbix) dashboard file
├── screenshots/        # Previews of all 5 dashboard pages
└── README.md           # Project documentation & workflow 
```
---
## 🚀 How to Run
```text
Clone or download this repository.

Open the .pbix file inside powerbi/ using Power BI Desktop.

Check screenshots/ for quick previews without opening Power BI Desktop.

Test company-level security roles under Modeling → Manage Roles → View As[cite: 8].
```
---
## 👤 Author
```text
Vansh Sunil Chauhan
GitHub: https://github.com/CodeVansh-22
LinkedIn: https://www.linkedin.com/in/vanshchauhan22

GitHub: https://github.com/CodeVansh-

LinkedIn: https://www.linkedin.com/in/vanshchauhan22
