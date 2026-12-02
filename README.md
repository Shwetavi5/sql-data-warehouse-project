# Data Warehouse and Analytics Project

## Overview

This project focuses on building an end-to-end data warehouse using Microsoft SQL Server. It covers the process of ingesting, transforming, cleaning, and integrating data from multiple source systems to create a reliable foundation for business intelligence and analytics.

The project follows the **Medallion Architecture (Bronze, Silver, and Gold)** and applies fundamental data engineering practices, including ETL development, data quality validation, data modeling, and analytical SQL development.

The goal is to gain hands-on experience designing and implementing a modern data warehouse while developing practical skills in SQL development, data engineering, and data analytics.

---

## Data Architecture

The project follows the Medallion Architecture, which organizes data into three layers:

### 1. Bronze Layer – Raw Data
- Stores raw data ingested from CRM and ERP source systems.
- Loads data directly from CSV files into SQL Server.
- Preserves the original source data without applying transformations.

### 2. Silver Layer – Cleaned and Transformed Data
- Cleans and standardizes raw data.
- Handles missing values, duplicates, and inconsistent data.
- Applies data quality checks and transformation rules.
- Integrates data from different source systems.

### 3. Gold Layer – Business-Ready Data
- Organizes transformed data into a Star Schema.
- Implements fact and dimension tables.
- Provides structured, analytics-ready datasets.
- Supports business reporting and analytical SQL queries.

---

## Project Objectives

The project covers the following areas:

1. **Data Architecture:** Design a data warehouse using the Bronze, Silver, and Gold layers.
2. **Data Ingestion:** Load CRM and ERP source data from CSV files into SQL Server.
3. **ETL Development:** Build SQL-based processes to extract, transform, and load data.
4. **Data Quality:** Identify and resolve data inconsistencies through cleansing and validation.
5. **Data Modeling:** Develop fact and dimension tables using a Star Schema.
6. **Analytics and Reporting:** Write SQL queries to analyze customer behavior, product performance, and sales trends.
7. **Documentation:** Document the architecture, data models, transformations, and analytical findings.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Azure Virtual Machine | Hosting the SQL Server environment |
| Windows Server 2025 | Operating system |
| Microsoft SQL Server 2025 Developer Edition | Relational database engine |
| SQL Server Management Studio (SSMS) | Database development and administration |
| Windows App for macOS | Remote access to the Azure VM |
| Git | Version control |
| GitHub | Source code management and documentation |
| Draw.io | Architecture and data model diagrams |
| Notion | Project planning and task tracking |

### Development Environment

The project uses a cloud-hosted Microsoft SQL Server environment deployed on an Azure Windows Virtual Machine.

The development environment consists of:

- **Cloud Platform:** Microsoft Azure
- **Virtual Machine:** Windows Server 2025
- **Database Engine:** SQL Server 2025 Developer Edition
- **Database Management:** SQL Server Management Studio (SSMS)
- **Local Machine:** MacBook Pro
- **Remote Access:** Windows App for macOS

The Windows environment is accessed remotely from macOS. SQL scripts are developed and executed within SSMS, while Git and GitHub are used to manage project files, SQL scripts, and documentation.

---

## Project Requirements

### Data Engineering – Building the Data Warehouse

**Objective:** 

Build a modern SQL Server data warehouse that consolidates sales data from CRM and ERP source systems into a structured data model for analytical reporting.

**Specifications:**

- **Data Sources:** Import data from two source systems (CRM and ERP) provided as CSV files.
- **Data Ingestion:** Load raw source data into the Bronze layer.
- **Data Quality:** Identify and resolve data quality issues before analytical use.
- **Data Integration:** Combine data from both source systems into a unified data model.
- **Data Transformation:** Clean, standardize, and transform data in the Silver layer.
- **Data Modeling:** Create fact and dimension tables in the Gold layer using a Star Schema.
- **Data Scope:** Focus on the latest available dataset; historical data tracking is outside the project scope.
- **Documentation:** Document the data architecture, data flow, and data models.

### Data Analytics – Business Intelligence

**Objective:**

Develop SQL-based analytical queries to generate insights into business performance.

The analysis will focus on:

- **Customer Behavior:** Understand customer distribution, purchasing patterns, and customer-related trends.
- **Product Performance:** Evaluate product sales and identify top-performing products.
- **Sales Trends:** Analyze sales performance across different periods and identify business trends.

The resulting analysis will demonstrate how a well-structured data warehouse can support business reporting and decision-making.

---

## Repository Structure

```text
data-warehouse-project/
│
├── datasets/                  # Raw CRM and ERP CSV files
│
├── docs/                      # Project documentation
│   ├── etl.drawio
│   ├── data_architecture.drawio
│   ├── data_architecture.png
│   ├── data_catalog.md
│   ├── data_flow.drawio
│   ├── data_models.drawio
│   ├── naming-conventions.md
│   └── requirements.md
│
├── scripts/                   # SQL scripts
│   ├── bronze/                # Raw data ingestion
│   ├── silver/                # Data cleansing and transformation
│   └── gold/                  # Analytical models and views
│
├── tests/                     # Data quality and validation scripts
│
├── README.md
├── .gitignore
└── LICENSE
```

---

## Project Progress

### Environment Setup
- [x] Create GitHub repository.
- [x] Create Azure account and activate trial subscription.
- [x] Provision Azure Windows Virtual Machine.
- [x] Install SQL Server 2025 Developer Edition.
- [x] Install SQL Server Management Studio (SSMS).
- [x] Configure remote access using Windows App on macOS.
- [x] Set up the project files in the Windows environment.

### Data Warehouse Development
- [ ] Review CRM and ERP source datasets.
- [ ] Understand source tables and relationships.
- [ ] Review the project architecture and requirements.
- [ ] Implement the Bronze layer.
- [ ] Implement the Silver layer.
- [ ] Implement the Gold layer.
- [ ] Develop data quality checks.
- [ ] Design and implement the Star Schema.
- [ ] Validate data transformations.

### Analytics and Documentation
- [ ] Develop customer analytics queries.
- [ ] Analyze product performance.
- [ ] Analyze sales trends.
- [ ] Document business insights.
- [ ] Finalize project documentation.

---

## Important Project Resources

- [Project Datasets](./datasets/) – Source CRM and ERP datasets.
- [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server/sql-server-downloads) – Database engine.
- [SQL Server Management Studio](https://learn.microsoft.com/en-us/ssms/download-sql-server-management-studio-ssms) – Database management and development.
- [Microsoft Azure](https://portal.azure.com/) – Cloud infrastructure.
- [GitHub](https://github.com/) – Source code management.
- [Draw.io](https://app.diagrams.net/) – Architecture and data modeling diagrams.
- [Notion](https://www.notion.com/) – Project planning and task tracking.
- [Project Roadmap](https://thankful-pangolin-2ca.notion.site/SQL-Data-Warehouse-Project-16ed041640ef80489667cfe2f380b269) – Project phases and implementation tasks.

For detailed technical specifications, refer to `docs/requirements.md`.

---

## License

This project is intended for educational and portfolio purposes.

A specific open-source license will be added if the project is distributed under an applicable license.

---

## About

This project is part of my hands-on learning journey in SQL development, data engineering, and data warehousing.

Through this implementation, I aim to strengthen my understanding of SQL Server, ETL processes, data transformation, data quality, dimensional modeling, and analytical SQL.

The focus is not just on completing the project but also on understanding the reasoning behind each stage of building an end-to-end data warehouse.
