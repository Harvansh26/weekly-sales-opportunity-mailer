<div align="center">



\# 🚀 Weekly Sales Opportunity Mailer



\### Business Intelligence | Power BI | Desktop Automation



\*\*Turning weekly product performance data into actionable business opportunities.\*\*



</div>



\---



\## 📌 Project Overview



The \*\*Weekly Sales Opportunity Mailer\*\* is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly performance data and automatically deliver actionable reports.



The project combines \*\*Power BI, Power Query, DAX, Microsoft Excel, Power Automate Desktop, PowerShell, CSV and HTML-based email reporting\*\* to transform a repetitive reporting process into a structured and automated workflow.



The solution covers the reporting cycle from data analysis and opportunity identification to automated email distribution, file archiving and execution logging.



\---



\## 🏢 The Business Problem



Businesses regularly analyze product performance data to identify products that meet specific revenue and performance requirements.



However, this process often involves repetitive manual activities:



\- Reviewing weekly product performance data.

\- Identifying products that meet business criteria.

\- Extracting qualifying records.

\- Preparing reports for stakeholders.

\- Sending reports through email.

\- Maintaining report archives and execution records.



Performing these activities manually every week can consume time and introduce inconsistencies.



\### 💡 The Business Need



A structured reporting workflow that can identify relevant opportunities, generate reports automatically, distribute information and maintain execution records with minimal repetitive effort.



\---



\## 💡 The Solution



I developed a Business Intelligence and desktop automation workflow that connects data analysis with automated operational reporting.



\*\*Power BI\*\* is used to analyze weekly product performance and identify qualifying opportunities based on predefined business rules.



The filtered records are exported into a CSV file and processed through \*\*Power Automate Desktop\*\*, which dynamically generates an HTML email report, sends the report, archives the processed file and records execution information.



\### The workflow automates:



\- Opportunity identification.

\- CSV processing and filtering.

\- Opportunity count calculation.

\- Dynamic HTML email generation.

\- Automated email distribution.

\- CSV file archiving.

\- Timestamp-based execution logging.



\---



\## 🎯 Opportunity Identification Rules



Products are included in the opportunity report only when they satisfy all three conditions.



| Business Metric | Condition |

|---|---|

| High Opportunity Flag | 1 |

| Last Week Position | ≤ 20 |

| Last Week Revenue | ≥ 50,000 |



These rules ensure that the reporting workflow focuses on products meeting the predefined business requirements.



\---



\## 📊 Power BI Dashboard



The Power BI dashboard provides an interactive overview of weekly product performance and qualifying sales opportunities.



\### Dashboard Capabilities



\- KPI-based performance overview.

\- Total opportunity revenue.

\- Average product position.

\- Country-wise revenue analysis.

\- Weekly revenue trend analysis.

\- Product-level opportunity tracking.

\- Interactive data exploration.

\- Detailed opportunity records.



\### Executive Overview



The executive dashboard provides a consolidated view of product performance, revenue trends, country-level performance and identified opportunities.



!\[Executive Dashboard](Screenshots/01\_Executive\_Overview.png)



\### Opportunity Details



The detailed report provides product-level information, including country, keyword, order code, fiscal week, position, revenue and owner email.



!\[Opportunity Details](Screenshots/02\_Opportunity\_Details.png)



\---



\## 🔄 End-to-End Workflow



```mermaid

flowchart TD

&#x20;   A\[Weekly Product Performance Data] --> B\[Excel and Data Files]

&#x20;   B --> C\[Power BI]

&#x20;   C --> D\[Power Query Data Transformation]

&#x20;   D --> E\[DAX Business Rules]

&#x20;   E --> F\[Opportunity Dashboard]

&#x20;   F --> G\[Export CSV]

&#x20;   G --> H\[Power Automate Desktop]

&#x20;   H --> I\[Read and Filter CSV]

&#x20;   I --> J\[Generate Dynamic HTML Report]

&#x20;   J --> K\[Send Email via Gmail SMTP]

&#x20;   K --> L\[Archive CSV]

&#x20;   L --> M\[Execution Logging]

