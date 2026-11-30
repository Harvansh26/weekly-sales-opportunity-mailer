<div align="center">



\# 🚀 Weekly Sales Opportunity Mailer



\### Business Intelligence | Reporting Automation | Power BI



\*\*Turning weekly product data into actionable business opportunities.\*\*



</div>



\---



\## 📌 PROJECT OVERVIEW



The \*\*Weekly Sales Opportunity Mailer\*\* is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly sales performance data and automatically deliver actionable reports.



By combining Power BI, Microsoft Excel, Power Automate Desktop, PowerShell and HTML email reporting, this project transforms a repetitive reporting process into a structured automated workflow.



The solution covers the complete reporting cycle — from data analysis and opportunity identification to email distribution, file archiving and execution logging.



\---



\## 🏢 THE BUSINESS PROBLEM



Businesses regularly analyse product-performance data to identify products that meet specific revenue and performance requirements.



Traditionally, this process involves manually:



\- Reviewing weekly performance datasets.

\- Identifying qualifying products.

\- Filtering and exporting relevant records.

\- Preparing stakeholder reports.

\- Sending emails.

\- Maintaining historical records.



These repetitive activities consume time and create opportunities for inconsistencies.



\### 🎯 Objective



Build an integrated Business Intelligence and automation solution that identifies qualifying sales opportunities, generates reports, distributes them automatically and maintains execution records.



\---



\## 💡 THE SOLUTION



The solution combines analytical reporting with desktop automation.



\*\*Power BI\*\* analyses product performance and applies business-defined opportunity rules. Qualifying records are exported into CSV format and processed through \*\*Power Automate Desktop\*\*, which dynamically generates a formatted HTML email.



Following report delivery, the automation archives the CSV and records execution details.



<div align="center">



\*\*ANALYSE → IDENTIFY → REPORT → DISTRIBUTE → ARCHIVE → TRACK\*\*



</div>



\---



\## 🎯 BUSINESS RULES



| Qualification | Requirement |

|---|---|

| High Opportunity Flag | `1` |

| Last Week Position | `<= 20` |

| Last Week Revenue | `>= 50,000` |



Products must satisfy all three conditions to be included in the automated report.



\---



\## 📊 POWER BI DASHBOARD



The dashboard provides a visual overview of weekly product performance and qualifying opportunities.



\*\*Key insights and capabilities:\*\*



\- Total identified opportunities

\- Average product position

\- Total opportunity revenue

\- Weekly revenue trends

\- Country-wise revenue analysis

\- Opportunity distribution by country

\- Product-level performance tracking



\### Executive Overview



!\[Executive Overview](Screenshots/01\_Executive\_Overview.png)



\### Opportunity Details



!\[Opportunity Details](Screenshots/02\_Opportunity\_Details.png)



\---



\## 🔄 AUTOMATION ARCHITECTURE



```mermaid

flowchart TD

&#x20;   A\[Weekly Performance Data] --> B\[Excel and Data Files]

&#x20;   B --> C\[Power BI]

&#x20;   C --> D\[Power Query]

&#x20;   D --> E\[DAX Business Rules]

&#x20;   E --> F\[Opportunity Report]

&#x20;   F --> G\[CSV Export]

&#x20;   G --> H\[Power Automate Desktop]

&#x20;   H --> I\[CSV Processing]

&#x20;   I --> J\[Dynamic HTML Report]

&#x20;   J --> K\[Automated Email]

&#x20;   K --> L\[CSV Archiving]

&#x20;   L --> M\[Execution Logging]

