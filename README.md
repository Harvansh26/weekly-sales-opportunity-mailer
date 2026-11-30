\# 🚀 Weekly Sales Opportunity Mailer

\### Business Intelligence × Desktop Automation × Automated Reporting



<p align="center">

&#x20; <b>Identify sales opportunities. Automate reporting. Deliver insights.</b>

</p>



\---



\## 📌 Project Overview



The \*\*Weekly Sales Opportunity Mailer\*\* is a Business Intelligence and process automation solution built to identify high-potential product opportunities from weekly performance data and automatically distribute actionable reports.



The project combines \*\*Power BI, Microsoft Excel, Power Automate Desktop, PowerShell and HTML-based email reporting\*\* to transform a repetitive reporting process into a structured and automated workflow.



Instead of manually reviewing datasets, identifying qualifying products, preparing reports, sending emails and maintaining records, the workflow automates these repetitive steps to make opportunity reporting more consistent and efficient.



\---



\## 🏢 The Business Problem



Businesses working with weekly product-performance data need to identify products that represent meaningful sales opportunities.



However, a typical reporting process can involve several manual steps:



\- Reviewing weekly product-performance data.

\- Identifying products meeting business-defined criteria.

\- Filtering and extracting relevant records.

\- Preparing reports for stakeholders.

\- Sending reports through email.

\- Maintaining historical reports and execution records.



When performed manually every week, this process can become repetitive, time-consuming and prone to inconsistencies.



<details>

<summary><b>Why this matters to a business</b></summary>



Manual reporting creates operational overhead. Teams spend time preparing and distributing information instead of focusing on analyzing opportunities and taking action.



A structured reporting automation workflow can reduce repetitive work, standardize reporting and deliver relevant information more consistently.



</details>



\## 💡 The Solution



I developed a workflow that combines Business Intelligence reporting with desktop automation.



\*\*Power BI\*\* analyzes product performance and identifies qualifying opportunities using predefined business rules. The filtered data is exported, processed through Power Automate Desktop, converted into a dynamically generated HTML email report, and distributed automatically.



The workflow also archives the processed report and maintains a timestamp-based execution log.



<text color="success" weight="medium">The result is an end-to-end reporting workflow that connects analysis, reporting, distribution and record keeping.</text>



\---



\## 🎯 Business Rules



The automation identifies products that satisfy all three conditions:



| Criteria | Condition |

|---|---|

| High Opportunity Flag | `1` |

| Last Week Position | `<= 20` |

| Last Week Revenue | `>= 50,000` |



Only products meeting these conditions are included in the opportunity report.



These rules help focus the report on products that meet predefined performance and opportunity requirements.



\---



\## 📊 Power BI Dashboard



The dashboard provides a visual overview of weekly product performance and sales opportunities.



\### Key capabilities



\- KPI-based performance overview

\- Country-wise performance analysis

\- Product-level opportunity tracking

\- Weekly performance monitoring

\- Interactive dashboard analysis

\- Detailed opportunity records



\### Executive Overview



!\[Executive Overview](Screenshots/01\_Executive\_Overview.png)



\### Opportunity Details



!\[Opportunity Details](Screenshots/02\_Opportunity\_Details.png)



\---



\## 🔄 End-to-End Workflow



```mermaid

flowchart TD

&#x20;   A\[Weekly Product Performance Data] --> B\[Microsoft Excel / Data Files]

&#x20;   B --> C\[Power BI]

&#x20;   C --> D\[Data Transformation - Power Query]

&#x20;   D --> E\[Business Rules - DAX]

&#x20;   E --> F\[Opportunity Report]

&#x20;   F --> G\[Export CSV]

&#x20;   G --> H\[Power Automate Desktop]

&#x20;   H --> I\[Read and Process CSV]

&#x20;   I --> J\[Generate Dynamic HTML]

&#x20;   J --> K\[Send Email via Gmail SMTP]

&#x20;   K --> L\[Archive CSV]

&#x20;   L --> M\[Update Execution Log]

```



\---



\## 🛠️ Technology Stack



| Technology | Role in the Project |

|---|---|

| \*\*Microsoft Power BI\*\* | Interactive dashboard development and business performance analysis |

| \*\*Microsoft Excel\*\* | Spreadsheet-based data handling and supporting data workflow |

| \*\*Power Query\*\* | Data transformation and preparation |

| \*\*DAX\*\* | Implementing business rules and opportunity logic |

| \*\*Power Automate Desktop\*\* | Automating CSV processing, report generation, email delivery, archiving and logging |

| \*\*PowerShell\*\* | Project directory setup and command-line file management |

| \*\*CSV\*\* | Data transfer between reporting and automation stages |

| \*\*HTML\*\* | Dynamic formatting of the email report |

| \*\*Gmail SMTP\*\* | Automated report delivery |



\---



\## 🤖 Automation Capabilities



\### 1. Opportunity Report Processing



The workflow reads the exported CSV file and processes the data using Power Automate Desktop.



\### 2. Data Filtering



The automation applies the configured opportunity criteria to ensure the report contains relevant records.



\### 3. Dynamic HTML Email Generation



The qualifying records are converted into an HTML table, creating a structured and readable email report.



\### 4. Automated Email Distribution



The generated report is delivered through Gmail SMTP without manually preparing and sending the report.



\### 5. Automated File Archiving



The processed CSV file is copied into the project's Archive directory to maintain a record of the report output.



\### 6. Execution Logging



The workflow maintains a log containing:



\- Execution timestamp

\- Report name

\- Opportunity count

\- Email delivery status

\- CSV archival status



\---



\## 📧 Automated Email Report



The automation generates and sends a formatted email containing the identified sales opportunities.



The email includes:



\- Report heading

\- Opportunity selection criteria

\- Dynamically populated product table

\- Product performance information



!\[Automated Email Report](Screenshots/03\_Automated\_Email.png)



\---



\## 📝 Automation Execution Log



Each successful run records execution information for traceability.



Example:



```text

\[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully

```



The log allows the execution history to be reviewed without manually tracking each reporting run.



!\[Execution Log](Screenshots/05\_Execution\_Log.png)



\---



\## 🖥️ Power Automate Desktop Workflow



The automation flow connects the different reporting stages:



\- CSV file validation

\- CSV reading

\- Data filtering

\- Opportunity count calculation

\- HTML report generation

\- Email delivery

\- CSV archiving

\- Timestamp-based logging



!\[Power Automate Desktop Flow](Screenshots/04\_Automation\_Flow.png)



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

│

├── Logs/

│   └── RunLog.txt

│

├── Screenshots/

│   ├── 01\_Executive\_Overview.png

│   ├── 02\_Opportunity\_Details.png

│   ├── 03\_Automated\_Email.png

│   ├── 04\_Automation\_Flow.png

│   └── 05\_Execution\_Log.png

│

└── README.md

```



\---



\## 📈 Business Value



| Business Challenge | Implemented Solution | Business Value |

|---|---|---|

| Manual opportunity identification | Rule-based opportunity filtering | Consistent opportunity identification |

| Repetitive report preparation | Automated HTML report generation | Reduced repetitive reporting effort |

| Manual report distribution | Automated email delivery | Faster report distribution |

| Manual file management | Automated CSV archiving | Organized report records |

| Limited execution visibility | Timestamp-based logging | Improved traceability |

| Scattered reporting workflow | Integrated BI and automation workflow | More structured reporting process |



\---



\## 🧠 Key Learnings



Building this project helped me understand how Business Intelligence and process automation can be integrated to solve practical business problems.



\- Developing interactive dashboards using Power BI.

\- Transforming data using Power Query.

\- Implementing business logic using DAX.

\- Working with Microsoft Excel and CSV-based data workflows.

\- Building desktop automation workflows using Power Automate Desktop.

\- Generating dynamic HTML content.

\- Integrating email delivery through SMTP.

\- Automating file archiving and execution logging.

\- Using PowerShell for project setup and directory management.

\- Connecting analytics with operational reporting workflows.



\---



\## 🔮 Future Improvements



\- Scheduled execution of the automation.

\- Automated refresh of the Power BI dataset.

\- Country-based email distribution using Owner Email.

\- Failure handling and error notification mechanisms.

\- Fully automated reporting without manual CSV export.



\---



<p align="center">

&#x20; <b>Turning weekly performance data into actionable opportunities through Business Intelligence and automation.</b>

</p>



