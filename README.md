

<div align="center">



\# 🚀 Weekly Sales Opportunity Mailer



\### Business Intelligence | Reporting Automation | Power BI



\*\*Turning weekly product-performance data into actionable business opportunities.\*\*



Automated opportunity identification • Interactive analytics • Email reporting



</div>



\---



\## 📌 Project Overview



The \*\*Weekly Sales Opportunity Mailer\*\* is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly performance data and automatically distribute actionable reports.



By combining \*\*Power BI, Microsoft Excel, Power Automate Desktop, PowerShell and HTML email reporting\*\*, this project transforms a repetitive reporting process into a structured automated workflow.



The solution covers the complete reporting cycle — from data analysis and opportunity identification to automated email delivery, file archiving and execution logging.



\---



\## 🏢 The Business Problem



Businesses regularly analyze weekly product-performance data to identify products that meet specific performance and revenue requirements.



Traditionally, this process involves manually reviewing datasets, filtering products, preparing reports, sending emails and maintaining records.



These repetitive tasks can consume time, create inconsistencies and delay the delivery of actionable information.



\### Business challenges addressed



\- Manual identification of qualifying products.

\- Repetitive report preparation.

\- Time-consuming report distribution.

\- Manual file archiving.

\- Limited visibility into automation execution history.



\---



\## 💡 The Solution



I developed a Business Intelligence and automation workflow that connects data analysis with automated reporting.



\*\*Power BI\*\* identifies qualifying products based on predefined business rules. The opportunity report is exported into CSV format and processed using \*\*Power Automate Desktop\*\*, which dynamically generates a formatted HTML email and distributes the report.



The workflow also archives the processed CSV file and maintains execution records.



\### Workflow highlights



\- Interactive Power BI dashboard.

\- Rule-based opportunity identification.

\- Automated CSV processing.

\- Dynamic HTML email generation.

\- Automated email delivery.

\- Report archiving.

\- Execution logging.



\---



\## 🎯 Opportunity Identification Rules



Products are included in the opportunity report only when they satisfy all three conditions.



| Business Metric | Condition |

|---|---|

| High Opportunity Flag | `1` |

| Last Week Position | `<= 20` |

| Last Week Revenue | `>= 50,000` |



These business rules ensure that the automated reporting process focuses on products meeting the predefined opportunity requirements.



\---



\## 📊 Power BI Dashboard



The dashboard provides an interactive overview of weekly product performance and qualifying sales opportunities.



\### Executive Overview



The dashboard helps monitor key performance indicators, revenue trends and country-level performance.



!\[Executive Overview](Screenshots/01\_Executive\_Overview.png)



\### Opportunity Details



The detailed report provides product-level information used to identify and monitor qualifying opportunities.



!\[Opportunity Details](Screenshots/02\_Opportunity\_Details.png)



\### Dashboard capabilities



\- KPI-based performance overview.

\- Total opportunity revenue.

\- Average product position.

\- Country-wise performance analysis.

\- Weekly revenue trend analysis.

\- Product-level opportunity tracking.

\- Interactive visual exploration.

\- Detailed opportunity records.



\---



\## 🔄 End-to-End Workflow



```mermaid

flowchart TD

&#x20;   A\[Weekly Product Performance Data] --> B\[Microsoft Excel]

&#x20;   B --> C\[Power BI]

&#x20;   C --> D\[Power Query Data Transformation]

&#x20;   D --> E\[DAX Business Rules]

&#x20;   E --> F\[Opportunity Report]

&#x20;   F --> G\[Export CSV]

&#x20;   G --> H\[Power Automate Desktop]

&#x20;   H --> I\[Read and Process CSV]

&#x20;   I --> J\[Generate HTML Email]

&#x20;   J --> K\[Send Email via Gmail SMTP]

&#x20;   K --> L\[Archive CSV]

&#x20;   L --> M\[Execution Logging]

```



\---



\## 🤖 Power Automate Desktop



The automation workflow handles report processing, email generation, delivery, archiving and logging.



\### Automation Workflow — Part 1



!\[Automation Flow Part 1](Screenshots/04\_Automation\_Flow(1-10).png)



\### Automation Workflow — Part 2



!\[Automation Flow Part 2](Screenshots/05\_Automation\_Flow(10-17).png)



\### Automation Workflow — Part 3



!\[Automation Flow Part 3](Screenshots/06\_Automation\_Flow(17-24).png)



\### Automation capabilities



\- CSV file validation.

\- CSV reading and processing.

\- Data filtering.

\- Opportunity count calculation.

\- Dynamic HTML report generation.

\- Automated email delivery.

\- CSV archiving.

\- Execution logging.



\---



\## 📧 Automated Email Report



The automation dynamically generates a structured HTML email containing the identified sales opportunities.



The report includes:



\- Report heading.

\- Opportunity selection criteria.

\- Dynamically populated product table.

\- Product performance information.



!\[Automated Email Report](Screenshots/03\_Automated\_Email.png)



\---



\## 🗂️ Automated Archiving



After report processing, the workflow copies the generated CSV report into the Archive directory.



This maintains a separate record of processed reports and helps organize reporting outputs.



\---



\## 📝 Execution Logging



The workflow maintains execution records to improve traceability and provide visibility into the reporting process.



Example:



```text

\[2026-11-30 16:34:18]

Weekly Sales Opportunity Report

Opportunities: 42

Email sent successfully

CSV archived successfully

```



\### Execution Log Screenshot



!\[Execution Log](Screenshots/07\_Execution\_Log.png)



\---



\## 🛠️ Technology Stack



| Technology | Purpose |

|---|---|

| Microsoft Power BI | Interactive dashboards and performance analysis |

| Microsoft Excel | Spreadsheet-based data handling |

| Power Query | Data cleaning and transformation |

| DAX | Business rules and opportunity identification |

| Power Automate Desktop | Desktop workflow automation |

| PowerShell | Project setup and command-line file management |

| CSV | Data transfer between reporting and automation |

| HTML | Dynamic formatting of automated email reports |

| Gmail SMTP | Automated email delivery |

| Git \& GitHub | Version control and project documentation |



\---



\## 📁 Project Structure



```text

PowerBI\_Automation\_Project/

│

├── Source/

│   ├── sales\_data.csv

│   ├── sales\_data.xlsx

│   └── Weekly\_Sales\_Automation.pbix

│

├── Output/

│   └── Sales\_Exceptions.csv

│

├── Archive/

│   └── Sales\_Exceptions.csv

│

├── Logs/

│   └── RunLog.txt

│

├── Screenshots/

│   ├── 01\_Executive\_Overview.png

│   ├── 02\_Opportunity\_Details.png

│   ├── 03\_Automated\_Email.png

│   ├── 04\_Automation\_Flow(1-10).png

│   ├── 05\_Automation\_Flow(10-17).png

│   ├── 06\_Automation\_Flow(17-24).png

│   └── 07\_Execution\_Log.png

│

└── README.md

```



\---



\## 📈 Business Value



| Business Challenge | Implemented Solution | Business Value |

|---|---|---|

| Manual opportunity identification | Rule-based filtering | Consistent opportunity identification |

| Repetitive report preparation | Dynamic HTML report generation | Reduced repetitive reporting effort |

| Manual report distribution | Automated email delivery | Faster report distribution |

| Manual file management | Automated CSV archiving | Organized report records |

| Limited execution visibility | Execution logging | Improved traceability |

| Disconnected reporting activities | Integrated BI and automation workflow | Structured reporting process |



\---



\## 🧠 Key Learnings



Building this project helped me understand how Business Intelligence and desktop automation can work together to solve practical business problems.



\- Developing interactive dashboards using Power BI.

\- Transforming data using Power Query.

\- Implementing business logic using DAX.

\- Working with Microsoft Excel and CSV-based workflows.

\- Building automation workflows using Power Automate Desktop.

\- Generating dynamic HTML content.

\- Integrating automated email delivery through SMTP.

\- Automating file archiving and execution logging.

\- Using PowerShell for project setup and file management.

\- Connecting analytics with operational reporting workflows.



\---



\## 🔮 Future Improvements



\- Scheduled execution of the automation.

\- Automated Power BI dataset refresh.

\- Country-based email distribution using Owner Email.

\- Failure handling and error notifications.

\- Fully automated reporting without manual CSV export.



\---



<div align="center">



\### Turning weekly performance data into actionable opportunities through Business Intelligence and automation.



</div>



