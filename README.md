<div align="center">

# ☁️ Azure End-to-End Data Engineering Solution for CRM Sales Data

[![Azure](https://img.shields.io/badge/Cloud-Microsoft_Azure-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com)
[![Databricks](https://img.shields.io/badge/Processing-Databricks-FF3621?logo=databricks&logoColor=white)](https://databricks.com)
[![Data Factory](https://img.shields.io/badge/Orchestration-Azure_Data_Factory-0078D4?logo=azure-data-factory&logoColor=white)](https://azure.microsoft.com/en-us/products/data-factory)
[![Synapse](https://img.shields.io/badge/Analytics-Azure_Synapse-0078D4?logo=microsoftazure&logoColor=white)](https://azure.microsoft.com/en-us/products/synapse-analytics)
[![Power BI](https://img.shields.io/badge/Visualization-Power_BI-F2C811?logo=powerbi&logoColor=black)](https://powerbi.microsoft.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
---
A production-grade data engineering project that builds a **complete analytics platform on Azure** — ingesting CRM sales data from **AWS S3**, transforming it through a **Medallion Architecture** in **Databricks**, serving it via **Azure Synapse Analytics**, and visualizing insights with **Power BI**.

</div>

---

## 📐 Architecture
<p align="center">
  <img src="images/pipeline.png" alt="End-to-End Pipeline Architecture" width="100%"/>
</p>

> **Data flows left-to-right**: Amazon S3 → Azure Data Factory → ADLS Gen2 → Databricks (Bronze → Silver → Gold) → ADLS Gen2 (Silver, Gold) → Azure Synapse Analytics → Power BI

---

## 📁 Source Data

The source dataset represents a **B2B CRM sales pipeline** hosted on **Amazon S3**, consisting of 5 CSV files:

| File | Description | Key Fields |
|------|-------------|------------|
| `accounts.csv` | Customer company profiles | `account`, `sector`, `revenue`, `employees`, `office_location` |
| `sales_pipeline.csv` | Individual sales opportunities | `opportunity_id`, `sales_agent`, `product`, `deal_stage`, `close_value` |
| `products.csv` | Product catalog | `product`, `series`, `sales_price` |
| `sales_teams.csv` | Sales team hierarchy | `sales_agent`, `manager`, `regional_office` |
| `data_dictionary.csv` | Schema documentation | `Table`, `Field`, `Description` |

---

## 🏗️ Project Components

### 1. Azure Resource Provisioning

| Resource | Purpose |
|----------|---------|
| **Resource Group** | Logical container to organize and manage all related Azure resources |
| **Storage Account (ADLS Gen2)** | Hierarchical namespace–enabled storage for the data lake |
| **Azure Data Factory** | Cloud ETL/ELT orchestration for data ingestion |
| **Azure Databricks** | Spark-based data processing and transformation |
| **Azure Key Vault** | Centralized secrets management (storage keys, credentials) |
| **Azure Synapse Analytics** | Serverless SQL serving layer for BI consumers |
| **Azure Logic Apps** | Automated email alerts on pipeline status |
| **Power BI** | Interactive dashboards and business reporting |

---

### 2. Data Ingestion — Azure Data Factory

Data is ingested from **AWS S3** into **ADLS Gen2** via an ADF Copy Activity pipeline:

```
Amazon S3 (Source)  ──►  ADLS Gen2 / bronze-crm (Sink)
```

**Pipeline Configuration:**

- **Linked Service**: AWS IAM user credentials (Access Key + Secret) stored as an ADF Linked Service
- **Source**: All raw files from the S3 bucket
- **Sink**: ADLS Gen2 target directory (`bronze-crm/`)
- **Metadata Enrichment**:
  - Current timestamp injected as additional metadata
  - Two derived columns added: `file_name` and `ingest_time`
- **Copy Behavior**: Preserve source folder hierarchy
- **File Format**: Matches the original format (CSV / Parquet) from source

**Monitoring & Alerting:**

- **Azure Monitor Metrics**: Track pipeline success/failure counts and run history
- **Triggers**: Configurable as time-based (scheduled), event-based, or custom triggers — all visible in the Monitor tab
- **Logic Apps Integration**: Automated email notifications on pipeline success or failure via Azure Logic Apps

---

### 3. Secrets Management — Azure Key Vault

Secrets are centralized in **Azure Key Vault** to avoid hardcoding credentials:

1. **Store secrets**: ADLS Gen2 storage account access key is imported into Key Vault via *Secrets → Generate/Import*
2. **Grant Databricks access**: Mount ADLS Gen2 in Databricks using:
   - Key Vault URI + Secret Name + Storage Account Name + Container Name
   - *Alternative*: Link via Unity Catalog as an external location using the storage resource ID

---

### 4. Data Transformation — Databricks (Medallion Architecture)

Data is processed through **three layers** using **Spark Declarative Pipelines** in a Unity Catalog with dedicated schemas:

| Layer | Schema | Description |
|-------|--------|-------------|
| 🥉 **Bronze** | `bronze` | Raw ingestion from ADLS Gen2 with metadata columns (`file_name`, `databricks_ingest_time`) |
| 🥈 **Silver** | `silver` | Cleaned, standardized, validated, and renamed data — written back to ADLS Gen2 |
| 🥇 **Gold** | `gold` | Aggregated, business-ready datasets for BI/AI consumption — written back to ADLS Gen2 |

**Transformation Highlights:**

```
Bronze  →  Ingest raw data + add file_name & databricks_ingest_time metadata
Silver  →  Rename columns, clean nulls, standardize formats, validate schemas
Gold    →  Aggregate metrics, build star-schema / BI-ready tables
```

Each layer writes its output back to **ADLS Gen2** as a sink, creating a curated data lake alongside the catalog.

---

### 5. Analytics Serving — Azure Synapse Analytics

- A **Synapse Serverless SQL Pool** is deployed pointing to the **Gold layer** in ADLS Gen2
- **SQL Views** are created on top of the Gold tables to serve as a clean, governed interface for BI consumers
- This decouples the analytical layer from the transformation layer

---

### 6. Visualization — Power BI

- **Power BI** connects to the **Synapse SQL endpoint**
- Interactive dashboards and reports are built on top of the Synapse views
- Provides self-service analytics for business stakeholders


---

## 🛡️ Security & Governance

| Concern | Solution |
|---------|----------|
| **Credential Management** | Azure Key Vault for all secrets (storage keys, AWS credentials) |
| **Access Control** | IAM roles for S3; RBAC for Azure resources; Unity Catalog for data access |
| **Monitoring** | ADF Monitor tab, Azure Metrics, Logic Apps email alerts |
| **Data Lineage** | Medallion architecture provides clear lineage from raw → curated |

---

## 🛠️ Tech Stack

<div align="center">

| Category | Technology |
|----------|-----------|
| **Source** | Amazon S3 |
| **Ingestion** | Azure Data Factory |
| **Storage** | Azure Data Lake Storage Gen2 |
| **Secrets** | Azure Key Vault |
| **Processing** | Azure Databricks (Apache Spark) |
| **Serving** | Azure Synapse Analytics |
| **Visualization** | Microsoft Power BI |
| **Alerting** | Azure Logic Apps |
| **Version Control** | Git |

</div>

---

## 📂 Repository Structure

```
├── images/
│   └── pipeline.png          # Architecture diagram
├── source-data/
│   ├── accounts.csv           # Customer accounts
│   ├── sales_pipeline.csv     # Sales opportunities
│   ├── products.csv           # Product catalog
│   ├── sales_teams.csv        # Team hierarchy
│   └── data_dictionary.csv    # Field descriptions
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Azure Subscription** with permissions to create resources
- **AWS Account** with an IAM user that has read access to the source S3 bucket
- **Databricks Workspace** (Premium tier recommended for Unity Catalog)
- **Power BI Desktop** or Power BI Pro license

### Deployment Steps

1. **Provision Azure Resources**: Create a Resource Group, then deploy Storage Account (with hierarchical namespace), Data Factory, Databricks, Key Vault, Synapse, and Logic Apps
2. **Configure Data Factory**: Create linked services for S3 (IAM credentials) and ADLS Gen2, then build the copy pipeline
3. **Set Up Key Vault**: Import the ADLS Gen2 access key and grant Databricks access
4. **Mount Storage in Databricks**: Use Key Vault–backed secret scope to mount ADLS Gen2
5. **Build Medallion Pipelines**: Create the Unity Catalog with Bronze/Silver/Gold schemas and deploy Spark Declarative Pipelines
6. **Deploy Synapse Views**: Connect Synapse to the Gold layer and create SQL views
7. **Connect Power BI**: Point Power BI to the Synapse SQL endpoint and build dashboards
8. **Enable Alerting**: Configure Logic Apps to send email notifications on ADF pipeline events

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

**Built with ❤️.**

*If you found this project helpful, please ⭐ star the repo!*

</div>
