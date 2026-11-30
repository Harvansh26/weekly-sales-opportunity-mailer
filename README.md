 <div align="center">

<h1>🚀 Weekly Sales Opportunity Mailer</h1>

<h3>Business Intelligence | Power BI | Desktop Automation</h3>

<p><b>Turning weekly product performance data into actionable business opportunities.</b></p>

</div>

---

<h2>📌 Project Overview</h2>

The <b>Weekly Sales Opportunity Mailer</b> is an end-to-end Business Intelligence and desktop automation project designed to identify high-potential products from weekly performance data and automatically deliver actionable reports.

The project integrates Power BI, Power Query, DAX, Microsoft Excel, Power Automate Desktop, PowerShell, CSV and HTML-based email reporting to transform a repetitive reporting process into a structured and automated workflow.

The solution connects data analysis, opportunity identification, report generation, automated email distribution, file archiving and execution logging.

---

<h2>🏢 The Business Problem</h2>

Businesses regularly analyze product performance data to identify products that meet specific revenue and performance requirements.

However, this process often involves several repetitive manual activities:

<ul>
<li>Reviewing weekly product performance data.</li>
<li>Identifying products that meet business criteria.</li>
<li>Extracting qualifying records.</li>
<li>Preparing reports for stakeholders.</li>
<li>Sending reports through email.</li>
<li>Maintaining report archives and execution records.</li>
</ul>

Performing these activities manually every week can consume time and introduce inconsistencies.

<h3>💡 The Business Need</h3>

A structured reporting workflow that identifies relevant opportunities, generates reports, distributes information and maintains execution records while reducing repetitive manual work.

---

<h2>💡 The Solution</h2>

I developed a Business Intelligence and desktop automation workflow that connects data analysis with automated operational reporting.

<b>Power BI</b> analyzes weekly product performance and identifies qualifying opportunities based on predefined business rules.

The filtered records are exported into a CSV file and processed through <b>Power Automate Desktop</b>, which dynamically generates an HTML email report, sends the report, archives the processed file and records execution information.

<h3>⚙️ The Workflow Automates</h3>

<ul>
<li>Opportunity identification.</li>
<li>CSV processing and filtering.</li>
<li>Opportunity count calculation.</li>
<li>Dynamic HTML email generation.</li>
<li>Automated email distribution.</li>
<li>CSV file archiving.</li>
<li>Timestamp-based execution logging.</li>
</ul>

---

<h2>🎯 Opportunity Identification Rules</h2>

Products are included in the opportunity report only when they satisfy all three conditions.

<table>
<thead>
<tr><th>Business Metric</th><th>Condition</th></tr>
</thead>
<tbody>
<tr><td>High Opportunity Flag</td><td>1</td></tr>
<tr><td>Last Week Position</td><td>≤ 20</td></tr>
<tr><td>Last Week Revenue</td><td>≥ 50,000</td></tr>
</tbody>
</table>

These rules ensure that the reporting workflow focuses on products meeting predefined business requirements.

---

<h2>📊 Power BI Dashboard</h2>

The dashboard provides an interactive overview of weekly product performance and qualifying sales opportunities.

<h3>Dashboard Capabilities</h3>

<ul>
<li>KPI-based performance overview.</li>
<li>Total opportunity revenue.</li>
<li>Average product position.</li>
<li>Country-wise revenue analysis.</li>
<li>Weekly revenue trend analysis.</li>
<li>Product-level opportunity tracking.</li>
<li>Interactive data exploration.</li>
<li>Detailed opportunity records.</li>
</ul>

<h3>Executive Overview</h3>

The executive dashboard provides a consolidated view of product performance, revenue trends, country-level performance and identified opportunities.

<p align="center">
<img src="Screenshots/01_Executive_Overview.png" alt="Executive Power BI Dashboard" width="100%">
</p>

<h3>Opportunity Details</h3>

The detailed report provides product-level information, including country, keyword, order code, fiscal week, position, revenue and owner email.

<p align="center">
<img src="Screenshots/02_Opportunity_Details.png" alt="Opportunity Details Dashboard" width="100%">
</p>

---

<h2>🔄 End-to-End Workflow</h2>

```mermaid
flowchart TD
    A[Weekly Product Performance Data] --> B[Excel and Data Files]
    B --> C[Power BI]
    C --> D[Power Query Data Transformation]
    D --> E[DAX Business Rules]
    E --> F[Opportunity Dashboard]
    F --> G[Export CSV]
    G --> H[Power Automate Desktop]
    H --> I[Read and Filter CSV]
    I --> J[Generate Dynamic HTML Report]
    J --> K[Send Email via Gmail SMTP]
    K --> L[Archive CSV]
    L --> M[Execution Logging]
```

---

<h2>🤖 Power Automate Desktop Workflow</h2>

The automation is built using Power Automate Desktop and connects the reporting and operational stages.

<h3>Workflow Components</h3>

<ul>
<li>CSV file validation.</li>
<li>CSV data extraction.</li>
<li>Business rule filtering.</li>
<li>Opportunity count calculation.</li>
<li>Dynamic HTML generation.</li>
<li>Email delivery.</li>
<li>CSV archiving.</li>
<li>Timestamp formatting.</li>
<li>Execution logging.</li>
</ul>

<h3>Automation Flow</h3>

The desktop automation processes the exported opportunity data and performs the configured reporting and distribution tasks.

<p align="center">
<img src="Screenshots/04_Automation_Flow.png" alt="Power Automate Desktop Workflow" width="100%">
</p>

---

<h2>📧 Automated Email Reporting</h2>

The automation dynamically generates a structured HTML email containing qualifying product opportunities.

The email includes:

<ul>
<li>Report heading.</li>
<li>Opportunity identification criteria.</li>
<li>Dynamically populated product table.</li>
<li>Country and product information.</li>
<li>Performance metrics.</li>
<li>Structured email formatting.</li>
</ul>

The email is delivered automatically through Gmail SMTP.

<p align="center">
<img src="Screenshots/03_Automated_Email.png" alt="Automated Email Report" width="100%">
</p>

---

<h2>📁 Automated File Archiving</h2>

After email delivery, the automation copies the processed opportunity CSV into the project's Archive directory.

This maintains historical report files and provides a structured record of processed outputs.

---

<h2>📝 Execution Logging</h2>

The workflow maintains a timestamp-based execution log to record information about each successful reporting run.

The log records:

<ul>
<li>Execution timestamp.</li>
<li>Report name.</li>
<li>Number of identified opportunities.</li>
<li>Email delivery status.</li>
<li>CSV archival status.</li>
</ul>

<h3>Example Execution Log</h3>

<pre>
[2026-11-30 16:34:18] | Weekly Sales Opportunity Report | Opportunities: 42 | Email sent successfully | CSV archived successfully
</pre>

<p align="center">
<img src="Screenshots/05_Execution_Log.png" alt="Automation Execution Log" width="100%">
</p>

---

<h2>🛠️ Technology Stack</h2>

<table>
<thead>
<tr><th>Technology</th><th>Role</th></tr>
</thead>
<tbody>
<tr><td>Microsoft Power BI</td><td>Interactive dashboard development and performance analysis</td></tr>
<tr><td>Microsoft Excel</td><td>Spreadsheet-based data handling</td></tr>
<tr><td>Power Query</td><td>Data cleaning and transformation</td></tr>
<tr><td>DAX</td><td>Business rules and opportunity identification logic</td></tr>
<tr><td>Power Automate Desktop</td><td>Desktop workflow automation</td></tr>
<tr><td>PowerShell</td><td>Project setup and command-line file management</td></tr>
<tr><td>CSV</td><td>Data transfer between reporting and automation stages</td></tr>
<tr><td>HTML</td><td>Dynamic formatting of automated email reports</td></tr>
<tr><td>Gmail SMTP</td><td>Automated email delivery</td></tr>
</tbody>
</table>

---

<h2>📈 Business Value</h2>

<table>
<thead>
<tr><th>Business Challenge</th><th>Implemented Solution</th><th>Business Value</th></tr>
</thead>
<tbody>
<tr><td>Manual opportunity identification</td><td>Rule-based opportunity filtering</td><td>Consistent opportunity identification</td></tr>
<tr><td>Repetitive report preparation</td><td>Automated HTML report generation</td><td>Reduced repetitive reporting effort</td></tr>
<tr><td>Manual email distribution</td><td>Automated email delivery</td><td>Faster report distribution</td></tr>
<tr><td>Manual file management</td><td>Automated CSV archiving</td><td>Organized reporting records</td></tr>
<tr><td>Limited execution visibility</td><td>Timestamp-based logging</td><td>Improved traceability</td></tr>
<tr><td>Disconnected reporting tasks</td><td>Integrated BI and automation workflow</td><td>Structured reporting process</td></tr>
</tbody>
</table>

---

<h2>📂 Project Structure</h2>

<pre>
Weekly_Sales_Opportunity_Mailer/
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
│
├── Logs/
│   └── RunLog.txt
│
├── Screenshots/
│   ├── 01_Executive_Overview.png
│   ├── 02_Opportunity_Details.png
│   ├── 03_Automated_Email.png
│   ├── 04_Automation_Flow.png
│   └── 05_Execution_Log.png
│
└── README.md
</pre>

---

<h2>🧠 Key Learnings</h2>

Building this project helped me understand how Business Intelligence and process automation can work together to solve repetitive business reporting tasks.

<ul>
<li>Building interactive dashboards using Power BI.</li>
<li>Transforming and preparing data using Power Query.</li>
<li>Implementing business logic using DAX.</li>
<li>Working with CSV-based data workflows.</li>
<li>Building desktop automation workflows using Power Automate Desktop.</li>
<li>Generating dynamic HTML email reports.</li>
<li>Integrating email delivery through SMTP.</li>
<li>Automating file archiving.</li>
<li>Implementing timestamp-based execution logging.</li>
<li>Using PowerShell for project setup and file management.</li>
<li>Connecting data analytics with operational workflows.</li>
</ul>

---

<h2>🔮 Future Improvements</h2>

<ul>
<li>Scheduled execution of the automation.</li>
<li>Automated Power BI dataset refresh.</li>
<li>Country-based email distribution using Owner Email.</li>
<li>Automated error handling and failure notifications.</li>
<li>Fully automated reporting without manual CSV export.</li>
<li>Integration with cloud-based workflow automation.</li>
</ul>

---

<div align="center">

<h3>🚀 Turning weekly performance data into actionable opportunities through Business Intelligence and automation.</h3>

</div>
