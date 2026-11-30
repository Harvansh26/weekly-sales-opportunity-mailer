
<div align="center">

# 🚀 Weekly Sales Opportunity Mailer

**Business Intelligence | Power BI | Desktop Automation | Automated Reporting**

*Turning weekly product performance data into actionable business opportunities.*

</div>

---

**📌 Project Overview**

The **Weekly Sales Opportunity Mailer** is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly performance data and automatically distribute actionable reports.

The project combines **Microsoft Power BI, Power Query, DAX, Excel, Power Automate Desktop, PowerShell, CSV processing and HTML-based email reporting** to transform a repetitive reporting process into a structured automated workflow.

The solution covers the reporting cycle from data analysis and opportunity identification to automated email distribution, file archiving and execution logging.

---

**🏢 The Business Problem**

Businesses regularly analyze product-performance data to identify products that meet specific revenue and performance requirements.

Manually performing this process can involve:

- 🔹 Reviewing large datasets every week.
- 🔹 Identifying products meeting business criteria.
- 🔹 Preparing reports for stakeholders.
- 🔹 Sending opportunity reports through email.
- 🔹 Maintaining historical records of reporting runs.

This repetitive process can consume time and increase the chances of manual errors.

**The solution:** Build a BI dashboard that identifies qualifying products and automate the reporting, email distribution, archival and logging process using Power Automate Desktop.

---

**🎯 Project Objectives**

- 📊 Analyze weekly product-performance data using Power BI.
- 🎯 Identify products meeting predefined business criteria.
- 🌍 Compare opportunities across multiple countries.
- 📈 Monitor revenue trends and product performance.
- 🤖 Automate report processing and email delivery.
- 📁 Archive generated reports automatically.
- 📝 Maintain execution logs for traceability.

---

**🎯 Opportunity Identification Rules**

Products are included in the opportunity report only when they satisfy all three business conditions.

| Business Metric | Condition |
|---|---|
| High Opportunity Flag | 1 |
| Last Week Position | ≤ 20 |
| Last Week Revenue | ≥ 50,000 |

These conditions ensure that the reporting workflow focuses on products meeting the predefined business requirements.

---

**📊 Power BI Dashboard**

The Power BI dashboard provides an interactive overview of weekly product performance and qualifying sales opportunities.

**Dashboard Capabilities**

- 📌 KPI-based performance overview.
- 💰 Total opportunity revenue.
- 📍 Average product position.
- 🌍 Country-wise performance analysis.
- 📈 Weekly revenue trend analysis.
- 🎯 Product-level opportunity tracking.
- 🔎 Interactive filtering and exploration.
- 📋 Detailed opportunity records.

**Executive Overview**

The dashboard provides a consolidated view of identified opportunities, revenue performance, country-wise distribution and weekly trends.

<div align="center">

<img src="Screenshots/01_Executive_Overview.png" width="100%" alt="Executive Overview Power BI Dashboard">

</div>

**Opportunity Details**

The detailed report provides a filtered list of qualifying products with their country, keyword, order code, fiscal week, product position, revenue and owner email.

<div align="center">

<img src="Screenshots/02_Opportunity_Details.png" width="100%" alt="Opportunity Details Dashboard">

</div>

---

**🤖 Desktop Automation Workflow**

Power Automate Desktop automates the operational steps that follow the Power BI reporting process.

**Automation Process**

1. 📂 Locate the exported opportunity CSV file.
2. 📥 Read and process the CSV data.
3. 🔎 Apply opportunity filters.
4. 🔢 Calculate the number of qualifying opportunities.
5. 🧾 Dynamically generate an HTML email report.
6. 📧 Send the formatted report through Gmail SMTP.
7. 📁 Archive the processed CSV file.
8. 🕒 Generate a timestamp for the execution.
9. 📝 Record execution details in the log file.

<div align="center">

<img src="Screenshots/03_Power_Automate_Flow.png" width="100%" alt="Power Automate Desktop Automation Flow">

</div>

---

**📧 Automated Email Reporting**

The automation dynamically generates a structured HTML email containing qualifying product opportunities.

The email report includes:

- 🌍 Country.
- 🔑 Keyword.
- 🆔 Order Code.
- 📅 Fiscal Week.
- 📍 Last Week Position.
- 💰 Last Week Revenue.
- 📩 Owner Email.

The report is delivered in a structured table format, making it easier for stakeholders to review and act on identified opportunities.

<div align="center">

<img src="Screenshots/04_Email_Report.png" width="100%" alt="Automated HTML Email Report">

</div>

---

**📁 Automated File Archiving**

After successful email delivery, the automation copies the generated CSV report into the project's Archive directory.

This provides a record of processed reports and helps maintain historical reporting data.

**📝 Execution Logging**

The workflow records execution information in a log file, including:

- 🕒 Execution timestamp.
- 📊 Number of identified opportunities.
- 📧 Email delivery status.
- 📁 CSV archival status.

**Example Execution Log**

```text
[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully
```

<div align="center">

<img src="Screenshots/05_Execution_Log.png" width="100%" alt="Automation Execution Log">

</div>

---

**🛠️ Technology Stack**

| Technology | Purpose |
|---|---|
| 📊 Microsoft Power BI | Interactive dashboards and performance analysis |
| 🔄 Power Query | Data cleaning and transformation |
| 🧮 DAX | Business rules and opportunity identification |
| 📗 Microsoft Excel | Spreadsheet-based data handling |
| 🤖 Power Automate Desktop | Desktop workflow automation |
| 💻 PowerShell | Project setup and command-line file management |
| 📄 CSV | Data transfer between reporting and automation stages |
| 🌐 HTML | Dynamic formatting of automated email reports |
| 📧 Gmail SMTP | Automated email delivery |

---

**📂 Project Structure**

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
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Opportunity_Details.png
│   ├── 03_Power_Automate_Flow.png
│   ├── 04_Email_Report.png
│   └── 05_Execution_Log.png
│
└── README.md
```

---

**💡 Business Value**

- ⚡ Reduces repetitive manual reporting work.
- 🎯 Standardizes opportunity identification.
- 📊 Provides visibility into product performance.
- 📧 Improves report distribution efficiency.
- 📁 Maintains historical reporting files.
- 📝 Supports traceability through execution logs.
- 🔄 Creates a repeatable weekly reporting workflow.

---

**📚 Key Learning Outcomes**

Through this project, I worked on:

- 📊 Developing interactive Power BI dashboards.
- 🔄 Data transformation using Power Query.
- 🧮 Implementing business logic using DAX.
- 🤖 Building desktop automation workflows.
- 📄 Processing CSV files through automation.
- 🌐 Creating dynamic HTML email content.
- 📧 Configuring automated email delivery.
- 📁 Automating file archival.
- 📝 Implementing execution logging.
- 🔗 Connecting Business Intelligence reporting with process automation.

---

<div align="center">

**🚀 Business Intelligence + Automation + Actionable Reporting**

*From weekly data analysis to automated business communication.*

</div>
