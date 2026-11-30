# 🚀 Weekly Sales Opportunity Mailer

**Business Intelligence | Power BI | Power Automate Desktop | Reporting Automation**

*Transforming weekly product-performance data into actionable business opportunities.*

---

## 📌 Project Overview

The **Weekly Sales Opportunity Mailer** is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly sales performance data and automatically deliver opportunity reports.

The solution combines **Power BI, Power Query, DAX, Excel, CSV processing, Power Automate Desktop and HTML email automation** to transform a repetitive reporting process into an automated workflow.

Instead of manually reviewing product performance, identifying qualifying opportunities, preparing reports and distributing them, this solution automates the process from analysis to email delivery, file archiving and execution logging.

---

## 🎯 Business Problem

Businesses often work with recurring product-performance reports to identify products that deserve attention from sales, marketing or business teams.

Manually identifying opportunities every week can lead to:

- Time-consuming report preparation
- Delays in identifying high-performing products
- Repetitive manual filtering
- Inconsistent report distribution
- Poor tracking of automation execution

The objective of this project was to create a structured and automated workflow that identifies qualifying products and distributes the results without requiring repetitive manual intervention.

---

## 💡 Business Solution

The project uses Power BI to analyze weekly product data and identify products meeting predefined business criteria.

The qualifying products are exported into a CSV file, which is then processed by Power Automate Desktop.

The automation filters the records, dynamically generates an HTML email report, sends the report, archives the processed CSV and records the execution details in a log file.

### Opportunity Identification Criteria

| Business Rule | Condition |
|---|---|
| High Opportunity Flag | 1 |
| Last Week Position | ≤ 20 |
| Last Week Revenue | ≥ 50,000 |

Products satisfying all three conditions are treated as high-opportunity products.

---

## 📊 Power BI Executive Dashboard

The Power BI dashboard provides a consolidated overview of identified product opportunities.

It includes:

- Total opportunity records
- Average last-week product position
- Total opportunity revenue
- Country-based filtering
- Weekly opportunity revenue trends
- Revenue comparison across countries
- High-opportunity product distribution

The dashboard allows users to explore product performance and identify opportunities across different countries.

![Power BI Executive Dashboard](screenshots/powerbi-dashboard.png)

---

## 🔎 Opportunity Details

A dedicated Opportunity Details report page displays the qualifying products along with relevant business information.

The table includes:

- Country
- Product Keyword
- Order Code
- Fiscal Week
- Last Week Position
- Last Week Revenue
- Owner Email

This detailed view helps users identify individual product opportunities and the associated owners.

![Opportunity Details](screenshots/opportunity-details.png)

---

## ⚙️ Desktop Automation Workflow

The automation is developed using **Microsoft Power Automate Desktop**.

It processes the exported opportunity CSV and performs the following operations:

1. Checks whether the exported CSV file exists.
2. Reads the CSV file into a data table.
3. Filters records based on the opportunity criteria.
4. Calculates the number of qualifying opportunities.
5. Dynamically generates an HTML email table.
6. Sends the opportunity report through email.
7. Copies the processed CSV file into the Archive directory.
8. Captures the execution timestamp.
9. Writes the execution details into a log file.

![Power Automate Desktop Workflow](screenshots/automation-flow-start.png)

The automation uses data-table processing, conditional logic, loops, variables, text manipulation and file operations to execute the reporting workflow.

---

## 📧 Automated Email Reporting

The automation dynamically generates a structured HTML email containing the qualifying product opportunities.

Rather than sending unformatted CSV data, the report is presented as a readable HTML table with organized columns and product information.

The email includes the opportunity data identified by the automation, making the report easier to review and share.

![Power Automate Email Workflow](screenshots/automation-flow-email-archive.png)

---

## 📁 Automated File Archiving

After successfully sending the report, the automation copies the processed CSV file into the project's Archive directory.

This helps maintain a record of the processed reports and supports tracking of previous executions.

The archiving process is integrated into the automation flow, eliminating the need for manual file management.

---

## 📝 Execution Logging

The automation maintains an execution log containing information about the reporting process.

The log records:

- Execution timestamp
- Report name
- Number of opportunities processed
- Email delivery status
- CSV archiving status

Example execution log:

```text
[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully
```

![Automation Execution Log](screenshots/execution-log.png)

This provides a simple audit trail of completed automation runs.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Power BI | Dashboard development and business reporting |
| Power Query | Data cleaning and transformation |
| DAX | Business logic and opportunity identification |
| Microsoft Excel | Data handling and supporting workflow |
| CSV | Data exchange between reporting and automation |
| Power Automate Desktop | Desktop workflow automation |
| HTML | Dynamic email report formatting |
| Gmail SMTP | Automated email delivery |
| Windows File System | File management, archiving and logging |

---

## 🔄 End-to-End Workflow

**Weekly Product Data → Power BI Analysis → Opportunity Identification → CSV Export → Power Automate Desktop → HTML Email Generation → Email Delivery → CSV Archiving → Execution Logging**

---

## 📂 Project Structure

```text
PowerBI_Automation_Project/
│
├── Source/
│   ├── sales_data.csv
│   ├── sales_data.xlsx
│   └── Weekly_Sales_Automation.pbix
│
├── Output/
│   └── Sales_Exceptions.csv
│
├── Archive/
│   └── Sales_Exceptions.csv
│
├── Logs/
│   └── RunLog.txt
│
└── README.md
```

---

## 📈 Business Impact

This project demonstrates how Business Intelligence and desktop automation can work together to streamline recurring reporting processes.

Key benefits include:

- Reduced manual reporting effort
- Faster identification of qualifying product opportunities
- Consistent business-rule-based filtering
- Structured and readable email reporting
- Automated report distribution
- Organized report archiving
- Execution tracking through timestamped logs

---

## 🧠 Skills Demonstrated

- Business Intelligence and Data Visualization
- Data Cleaning and Transformation
- Power Query
- DAX
- KPI Development
- Business Rule Implementation
- Power Automate Desktop
- Workflow Automation
- Data Table Processing
- Conditional Logic
- Looping and Variables
- HTML Email Generation
- SMTP Email Integration
- File Management and Archiving
- Automation Logging

---

## 🚀 Project Outcome

The **Weekly Sales Opportunity Mailer** demonstrates a practical integration of Business Intelligence and desktop automation to build an automated reporting solution.

The project moves beyond dashboard creation by connecting business analysis with automated report delivery, file management and execution tracking.

It showcases how data-driven insights can be converted into an operational workflow that reduces repetitive tasks and improves the efficiency of weekly business reporting.
