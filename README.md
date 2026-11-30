

<div align="center">



<h1>🚀 Weekly Sales Opportunity Mailer</h1>



<h3>Business Intelligence | Reporting Automation | Power BI</h3>



<p><b>Turning weekly product performance data into actionable business opportunities.</b></p>



</div>



<hr>



<h2>📌 Project Overview</h2>



The \*\*Weekly Sales Opportunity Mailer\*\* is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly sales performance data and automatically deliver actionable reports.



The solution combines \*\*Power BI, Microsoft Excel, Power Automate Desktop, PowerShell, CSV processing and HTML email reporting\*\* to transform a repetitive reporting process into an automated workflow.



Instead of manually reviewing product data, filtering opportunities, preparing reports, sending emails and maintaining records, this solution automates the reporting cycle — making the process more structured, consistent and efficient.



<hr>



<h2>🏢 The Business Problem</h2>



Businesses regularly analyse weekly product performance to identify products that meet specific revenue and performance requirements.



However, the reporting process often involves repetitive manual tasks:



\- Reviewing weekly product performance.

\- Identifying products that meet business criteria.

\- Filtering and extracting relevant records.

\- Preparing reports for stakeholders.

\- Sending reports through email.

\- Maintaining historical reports and execution records.



When performed every week, these tasks consume time and can introduce inconsistencies.



<p><b>The objective:</b> Build a workflow that automatically identifies qualifying sales opportunities and delivers a structured report without manually repeating the entire reporting process.</p>



<hr>



<h2>💡 The Solution</h2>



I built an integrated Business Intelligence and automation workflow that:



\- Analyses weekly product performance through Power BI.

\- Applies predefined business rules to identify qualifying opportunities.

\- Exports the filtered report into CSV format.

\- Processes the exported data using Power Automate Desktop.

\- Dynamically generates an HTML email report.

\- Sends the report automatically through Gmail SMTP.

\- Archives the processed CSV file.

\- Maintains an execution log with timestamp and process status.



<p align="center"><b>Analytics → Opportunity Identification → Automation → Email Reporting → Archiving → Logging</b></p>



<hr>



<h2>🎯 Opportunity Identification Rules</h2>



Products are included in the opportunity report only when they satisfy all three conditions:



| Business Metric | Condition |

|---|---|

| High Opportunity Flag | 1 |

| Last Week Position | ≤ 20 |

| Last Week Revenue | ≥ 50,000 |



These rules ensure that the reporting workflow focuses on products meeting the predefined business requirements.



<hr>



<h2>📊 Power BI Dashboard</h2>



The Power BI dashboard provides an interactive overview of weekly product performance and qualifying sales opportunities.



\*\*Dashboard capabilities:\*\*



\- KPI-based performance overview.

\- Total opportunity revenue.

\- Average product position.

\- Country-wise performance analysis.

\- Weekly revenue trend analysis.

\- Product-level opportunity tracking.

\- Interactive visual exploration.

\- Detailed opportunity records.



<h3>Executive Overview</h3>



!\[Executive Overview](Screenshots/01\_Executive\_Overview.png)



<h3>Opportunity Details</h3>



!\[Opportunity Details](Screenshots/02\_Opportunity\_Details.png)



<hr>



<h2>🔄 End-to-End Workflow</h2>



```mermaid

flowchart TD

&#x20;   A\[Weekly Product Performance Data] --> B\[Microsoft Excel / Data Files]

&#x20;   B --> C\[Power BI]

&#x20;   C --> D\[Power Query Data Transformation]

&#x20;   D --> E\[DAX Business Rules]

&#x20;   E --> F\[Opportunity Dashboard]

&#x20;   F --> G\[Export Opportunity CSV]

&#x20;   G --> H\[Power Automate Desktop]

&#x20;   H --> I\[Read and Filter CSV]

&#x20;   I --> J\[Generate Dynamic HTML Report]

&#x20;   J --> K\[Send Automated Email]

&#x20;   K --> L\[Archive CSV]

&#x20;   L --> M\[Execution Logging]

```



<hr>



<h2>🛠️ Technology Stack</h2>



| Technology | Purpose |

|---|---|

| \*\*Microsoft Power BI\*\* | Interactive dashboards and performance analysis |

| \*\*Microsoft Excel\*\* | Spreadsheet-based data handling and supporting workflow |

| \*\*Power Query\*\* | Data cleaning and transformation |

| \*\*DAX\*\* | Business rules and opportunity identification logic |

| \*\*Power Automate Desktop\*\* | Desktop workflow automation |

| \*\*PowerShell\*\* | Project setup and command-line file management |

| \*\*CSV\*\* | Data transfer between reporting and automation stages |

| \*\*HTML\*\* | Dynamic formatting of automated email reports |

| \*\*Gmail SMTP\*\* | Automated email delivery |



<hr>



<h2>🤖 Automation Features</h2>



<h3>1. CSV File Processing</h3>



The automation reads the exported opportunity dataset and processes the records using Power Automate Desktop.



<h3>2. Automated Filtering</h3>



The workflow applies the configured opportunity conditions to process qualifying records.



<h3>3. Opportunity Count Calculation</h3>



The flow calculates the number of qualifying records identified during the execution.



<h3>4. Dynamic HTML Email Generation</h3>



The qualifying records are converted into a structured HTML table, making the email report easier to read and review.



<h3>5. Automated Email Distribution</h3>



The generated report is sent through Gmail SMTP without manually preparing and sending the email.



<h3>6. File Archiving</h3>



The processed CSV is copied into the Archive directory to maintain a record of report outputs.



<h3>7. Execution Logging</h3>



The automation maintains a log containing:



\- Execution timestamp.

\- Report name.

\- Opportunity count.

\- Email delivery status.

\- CSV archival status.



<hr>



<h2>📧 Automated Email Report</h2>



The automation dynamically generates an HTML email containing the qualifying product opportunities.



The report includes:



\- Report heading.

\- Opportunity identification criteria.

\- Dynamically generated product table.

\- Country and product details.

\- Order information.

\- Revenue and performance details.



!\[Automated Email Report](Screenshots/03\_Automated\_Email.png)



<hr>



<h2>🖥️ Power Automate Desktop Workflow</h2>



The desktop automation connects the reporting stages and handles:



\- CSV file validation.

\- CSV reading.

\- Data filtering.

\- Opportunity count calculation.

\- Dynamic HTML generation.

\- Email delivery.

\- CSV archiving.

\- Execution logging.



<h3>Workflow Screenshots</h3>



<details>

<summary><b>Automation Flow – Part 1</b></summary>



!\[Automation Flow Part 1](Screenshots/04\_Automation\_Flow(1-10).png)



</details>



<details>

<summary><b>Automation Flow – Part 2</b></summary>



!\[Automation Flow Part 2](Screenshots/05\_Automation\_Flow(10-17).png)



</details>



<details>

<summary><b>Automation Flow – Part 3</b></summary>



!\[Automation Flow Part 3](Screenshots/06\_Automation\_Flow(17-24).png)



</details>



<hr>



<h2>📝 Execution Log</h2>



Each successful execution records important reporting and automation information.



Example:



```text

\[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully

```



The log provides visibility into completed executions and helps maintain a record of report distribution and file archiving.



!\[Execution Log](Screenshots/07\_Execution\_Log.png)



<hr>



<h2>📁 Project Structure</h2>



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



<hr>



<h2>📈 Business Value</h2>



| Business Challenge | Implemented Solution | Business Benefit |

|---|---|---|

| Manual opportunity identification | Rule-based filtering | Consistent opportunity identification |

| Repetitive report preparation | Dynamic HTML report generation | Reduced repetitive reporting work |

| Manual report distribution | Automated email delivery | Streamlined report distribution |

| Manual file management | Automated CSV archiving | Organized report records |

| Limited execution visibility | Timestamp-based logging | Improved traceability |

| Disconnected reporting tasks | Integrated BI and automation workflow | More structured reporting operations |



<hr>



<h2>🧠 Key Learnings</h2>



Through this project, I gained practical experience in:



\- Building interactive dashboards in Power BI.

\- Data transformation using Power Query.

\- Business rule implementation using DAX.

\- Working with Microsoft Excel and CSV workflows.

\- Building desktop automation workflows using Power Automate Desktop.

\- Dynamically generating HTML content.

\- Integrating email delivery through SMTP.

\- Automating file archiving and execution logging.

\- Using PowerShell for project setup and file management.

\- Integrating Business Intelligence with process automation.



<hr>



<h2>🔮 Future Enhancements</h2>



\- Scheduled automation execution.

\- Automated Power BI dataset refresh.

\- Country-specific report distribution using Owner Email.

\- Exception handling and failure notifications.

\- Fully automated reporting without manual CSV export.

\- Integration with additional business reporting systems.



<hr>



<div align="center">



<h3>📊 From weekly sales data to actionable business opportunities.</h3>



<b>Business Intelligence • Reporting Automation • Process Efficiency</b>



</div>



