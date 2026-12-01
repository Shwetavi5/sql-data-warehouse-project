
# Data Warehouse and Analytics Project

Welcome to my **Data Warehouse and Analytics Project** repository!

This project demonstrates an end-to-end data warehousing and analytics solution, covering the process of building a modern data warehouse using Microsoft SQL Server, from data ingestion and transformation to analytical reporting. Building a modern dara warehouse with SQL Server, including ETL processes, data modeling, and analytics.

The project follows industry-relevant data engineering practices and focuses on building a structured, reliable, and analytics-ready data warehouse using the Medallion Architecture.

---

## 🏗️ Data Architecture

The data architecture for this project follows the Medallion Architecture, consisting of three layers: **Bronze, Silver, and Gold**.

![Data Architecture](docs/data_architecture.png)

1. **Bronze Layer:** Stores raw data as received from the source systems. Data is ingested from CSV files into the SQL Server database without applying transformations.
2. **Silver Layer:** Performs data cleansing, standardization, and normalization to improve data quality and prepare the data for analysis.
3. **Gold Layer:** Contains business-ready data modeled into a Star Schema, including fact and dimension tables, to support reporting and analytical queries.

---

## 📖 Project Overview

This project involves:

1. **Data Architecture:** Designing a modern data warehouse using the Medallion Architecture (Bronze, Silver, and Gold layers).
2. **ETL Pipelines:** Extracting, transforming, and loading data from source systems into the data warehouse.
3. **Data Modeling:** Developing fact and dimension tables optimized for analytical queries.
4. **Data Quality:** Identifying and resolving data quality issues through cleansing and validation.
5. **Analytics & Reporting:** Developing SQL-based reports to generate actionable business insights.

🎯 This project demonstrates practical skills relevant to:

- SQL Development
- Data Engineering
- Data Warehousing
- ETL Development
- Data Modeling
- Data Analytics

---

## 🛠️ Tools & Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Azure Virtual Machine | Hosting the Windows Server environment |
| Windows Server 2025 | Operating system for the SQL Server environment |
| Microsoft SQL Server 2025 Developer Edition | Database engine |
| SQL Server Management Studio (SSMS) | Writing and executing SQL queries and managing databases |
| Windows App for macOS | Remotely accessing the Azure Windows VM |
| Git | Version control |
| GitHub | Source code hosting and project documentation |
| Draw.io | Designing data architecture and data models |
| Notion | Project planning and task tracking |

### Development Environment

The project uses a cloud-hosted Microsoft SQL Server environment running on an Azure Windows Virtual Machine.

The Azure VM runs Windows Server 2025 with SQL Server 2025 Developer Edition and SQL Server Management Studio (SSMS) installed.

The virtual machine is accessed remotely from a MacBook Pro using Windows App for macOS. Database development, SQL query execution, and database management are performed within the remote Windows environment.

Git and GitHub are used to manage SQL scripts, documentation, and project version history.

### Important Project Resources

- **[Project Datasets](datasets/):** Source CSV files used for the project.
- **[Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads):** Database engine.
- **[SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/download-sql-server-management-studio-ssms):** Database management and SQL development tool.
- **[Microsoft Azure](https://portal.azure.com/):** Cloud infrastructure hosting the SQL Server environment.
- **[GitHub](https://github.com/):** Version control and project repository.
- **[Draw.io](https://app.diagrams.net/):** Creating architecture, data flow, and data model diagrams.
- **[Notion](https://www.notion.com/):** Project management and task organization.
- **[Project Phases and Tasks](https://thankful-pangolin-2ca.notion.site/SQL-Data-Warehouse-Project-16ed041640ef80489667cfe2f380b269):** Detailed project roadmap and implementation steps.

---

## 🚀 Project Requirements

### Building the Data Warehouse (Data Engineering)

#### Objective

Develop a modern data warehouse using Microsoft SQL Server to consolidate sales data from multiple source systems, enabling analytical reporting and informed business decision-making.

#### Specifications

- **Data Sources:** Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality:** Identify and resolve data quality issues before using the data for analysis.
- **Integration:** Combine data from both source systems into a single, user-friendly data model designed for analytical queries.
- **Data Architecture:** Organize the data warehouse into Bronze, Silver, and Gold layers.
- **Data Modeling:** Design fact and dimension tables using a Star Schema.
- **Scope:** Focus on the latest available dataset; historization of data is not required.
- **Documentation:** Provide clear documentation of the data model to support business stakeholders and analytics teams.

### BI: Analytics & Reporting (Data Analysis)

#### Objective

Develop SQL-based analytics to deliver insights into:

- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights will help identify business patterns and provide useful metrics to support strategic decision-making.

For detailed project requirements, refer to [docs/requirements.md](docs/requirements.md).

---

## 📂 Repository Structure

```text
data-warehouse-project/
│
├── datasets/                           # Raw datasets (ERP and CRM CSV files)
│
├── docs/                               # Project documentation and architecture
│   ├── etl.drawio                      # ETL process diagram
│   ├── data_architecture.drawio        # Data warehouse architecture
│   ├── data_architecture.png           # Architecture diagram image
│   ├── data_catalog.md                 # Dataset and field descriptions
│   ├── data_flow.drawio                # Data flow diagram
│   ├── data_models.drawio              # Data models and Star Schema
│   ├── naming-conventions.md           # Naming conventions
│   └── requirements.md                 # Business and project requirements
│
├── scripts/                            # SQL scripts for ETL and transformations
│   ├── bronze/                         # Raw data ingestion scripts
│   ├── silver/                         # Data cleansing and transformation scripts
│   └── gold/                           # Analytical models and views
│
├── tests/                              # Data quality and validation scripts
│
├── README.md                           # Project overview and documentation
├── .gitignore                          # Files and directories ignored by Git
└── LICENSE                             # Project license (if applicable)
```

---

## 📌 Project Progress

- [x] Create GitHub repository.
- [x] Create Azure account and activate trial subscription.
- [x] Provision Azure Windows Virtual Machine.
- [x] Install SQL Server 2025 Developer Edition.
- [x] Install SQL Server Management Studio (SSMS).
- [x] Configure remote access using Windows App on macOS.
- [x] Review source datasets (ERP and CRM).
- [x] Design data warehouse architecture.
- [x] Implement Bronze Layer.
- [x] Implement Silver Layer.
- [x] Implement Gold Layer.
- [x] Develop data quality checks and validation scripts.
- [x] Perform data modeling and Star Schema implementation.
- [x] Develop analytical SQL queries.
- [x] Document business insights and project outcomes.

---

## 🛡️ License

This project is intended for educational and portfolio purposes.

A license will be added if the repository is distributed under a specific open-source license.

---

## 🌟 About This Project

This repository documents my hands-on learning journey in SQL development, data engineering, and data warehousing.

The goal is to understand each stage of building an end-to-end data warehouse, practice writing SQL Server queries, and develop a portfolio project that demonstrates practical data engineering concepts.
