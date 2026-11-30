# 🚀 Weekly Sales Opportunity Mailer

**Business Intelligence | Power BI | Power Automate Desktop | Reporting Automation**

*Transforming weekly product-performance data into actionable business opportunities.*

---

## 📌 Project Overview

The **Weekly Sales Opportunity Mailer** is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly sales performance data and automatically deliver actionable reports.

The solution combines Power BI, Power Query, DAX, Microsoft Excel, CSV processing, Power Automate Desktop and HTML email automation to transform a repetitive reporting process into an automated workflow.

Rather than manually reviewing product performance, filtering opportunities, preparing reports and distributing them, this solution automates the process from business analysis to email delivery, file archiving and execution logging.

---

## 🎯 Business Problem

Businesses regularly analyze product performance to identify products that meet specific revenue and performance requirements.

Performing this process manually every week can result in:

- Time-consuming report preparation
- Delays in identifying business opportunities
- Repetitive manual filtering
- Inconsistent report distribution
- Difficulty tracking completed reporting operations

The objective of this project was to build an automated workflow that identifies qualifying products and distributes the results while reducing repetitive manual work.

---

## 💡 Business Solution

The solution uses Power BI to analyze weekly product performance and identify products that meet predefined business criteria.

The qualifying records are exported into a CSV file, which is then processed by Power Automate Desktop.

The automation filters the records, generates a structured HTML email, sends the report, archives the processed CSV file and records execution details in a log file.

### Opportunity Identification Criteria

| Business Rule | Condition |
|---|---|
| High Opportunity Flag | 1 |
| Last Week Position | ≤ 20 |
| Last Week Revenue | ≥ 50,000 |

Products satisfying all three conditions are considered high-opportunity products.

---

## 📊 Executive Dashboard

The Power BI Executive Dashboard provides a consolidated overview of identified product opportunities.

It includes:

- Total opportunity records
- Average last-week position
- Total opportunity revenue
- Country-based filtering
- Weekly opportunity revenue trends
- Revenue comparison across countries
- High-opportunity products by country

The dashboard allows users to monitor product performance and explore opportunities across different markets.

![Executive Dashboard](screenshots/01_Executive_Overview.png)

---

## 🔎 Opportunity Details

The Opportunity Details page provides a detailed view of qualifying products identified using the predefined business rules.

The report includes:

- Country
- Keyword
- Order Code
- Fiscal Week
- Last Week Position
- Last Week Revenue
- Owner Email

This detailed view makes it easier to review individual opportunities and identify the corresponding business owners.

![Opportunity Details](screenshots/02_Opportunity_Details.png)

---

## 📧 Automated Email Reporting

The automation dynamically generates a structured HTML email containing qualifying product opportunities.

Instead of sending unformatted CSV data, the report is presented as a readable table containing relevant product and business information.

The automated report is designed to make opportunity information easier to review and distribute.

![Automated Email Report](screenshots/03_Automated_Email.png)

---

## ⚙️ Power Automate Desktop Workflow

The automation was developed using Microsoft Power Automate Desktop.

It processes the exported opportunity data and performs the following operations:

1. Checks whether the exported CSV file exists.
2. Reads the CSV file into a data table.
3. Filters records based on business criteria.
4. Calculates the number of qualifying opportunities.
5. Dynamically generates HTML email content.
6. Sends the report through email.
7. Copies the processed CSV file into the Archive directory.
8. Retrieves the execution date and time.
9. Writes execution details into a log file.

### Workflow – Data Processing and Filtering

![Automation Flow 1](screenshots/04_Automation_Flow%281-10%29.png)

### Workflow – HTML Report Generation and Email

![Automation Flow 2](screenshots/05_Automation_Flow%2810-17%29.png)

### Workflow – Archiving and Logging

![Automation Flow 3](screenshots/06_Automation_Flow%2817-24%29.png)

The automation utilizes data-table processing, conditional logic, loops, variables, text manipulation, email integration and file operations to execute the reporting process.

---

## 📁 Automated File Archiving

After the report is sent, the automation copies the processed CSV file into the project's Archive directory.

This helps maintain a record of processed reports and supports tracking of previous executions.

The archiving process is integrated into the workflow, eliminating the need for manual file management.

---

## 📝 Execution Logging

The automation maintains a log of the reporting process.

Each execution records:

- Execution timestamp
- Report name
- Number of opportunities processed
- Email delivery status
- CSV archiving status

Example execution log:

```text
[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully
```

![Execution Log](screenshots/07_Execution_Log.png)

The log provides a simple execution history and confirmation of the completed reporting workflow.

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
├── screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Opportunity_Details.png
│   ├── 03_Automated_Email.png
│   ├── 04_Automation_Flow(1-10).png
│   ├── 05_Automation_Flow(10-17).png
│   ├── 06_Automation_Flow(17-24).png
│   └── 07_Execution_Log.png
│
└── README.md
```

---

## 📈 Business Impact

The project demonstrates how Business Intelligence and desktop automation can work together to streamline recurring reporting processes.

- **Reduced manual effort:** Automates repetitive filtering, report preparation and distribution.
- **Faster opportunity identification:** Identifies qualifying products through predefined business rules.
- **Standardized reporting:** Produces structured and consistent email reports.
- **Automated distribution:** Sends reports without manually preparing each email.
- **Organized file management:** Archives processed reports automatically.
- **Execution traceability:** Maintains timestamped logs of completed operations.

---

## 🧠 Skills Demonstrated

- Business Intelligence and Data Visualization
- Data Cleaning and Transformation
- Power Query
- DAX
- KPI Development
- Business Rule Implementation
- Power Automate Desktop
- Desktop Workflow Automation
- Data Table Processing
- Conditional Logic
- Looping and Variables
- HTML Email Generation
- SMTP Email Integration
- File Management and Archiving
- Automation Logging

---

## 🚀 Project Outcome

The **Weekly Sales Opportunity Mailer** demonstrates a practical integration of Business Intelligence and desktop automation.

The project goes beyond dashboard development by connecting business analysis with automated report generation, email distribution, file archiving and execution tracking.

It showcases how analytical insights can be converted into an operational workflow that reduces repetitive tasks and improves the efficiency of weekly business reporting.
