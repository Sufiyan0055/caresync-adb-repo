# CareSync Health Network — End-to-End Hybrid Azure Data Engineering Platform

## 📌 Project Overview
**CareSync Health Network** is an end-to-end, metadata-driven hybrid data engineering and analytics solution built on **Microsoft Azure** and **Azure Databricks**. The platform ingests transactional healthcare data from an on-premise **SQL Server** alongside external flat files (**ADLS Gen2 CSVs**), processes them through a **Medallion Lakehouse Architecture** (`Landing → Bronze → Silver → Gold`), enforces data quality and incremental **Delta Lake `MERGE` (Upsert)** logic, automates email alerting, and delivers executive insights via **Databricks SQL Dashboards** and **Databricks Genie AI**.

---

## 🏗️ Architecture & Data Flow

```text
+-----------------------+       +-------------------------+

| On-Premise SQL Server |       | External Partner CSVs   |
| (hospitals, doctors,  |       | (insurance, lab_results,|
|  patients)            |       |  appointments, billing) |
+-----------+-----------+       +------------+------------+

            | (SHIR)                         | (Managed Identity)
            +---------------+----------------+
                            |
                            v
          +-----------------------------------+

          |     Azure Data Factory (ADF)      |
          |  • Metadata-Driven Orchestration  |
          |  • Watermark Incremental Tracking |
          |  • Audit & Retry Framework        |
          +-----------------+-----------------+
                            |
                            v
     +---------------------------------------------+

     |      Azure Data Lake Storage Gen2 (ADLS)    |
     |  • /landing (Timestamp-Partitioned Raw)     |
     +----------------------+----------------------+
                            |
                            v
     +---------------------------------------------+

     |   Azure Databricks (PySpark & Delta Lake)   |
     |  • Unity Catalog (3-Level Namespace)        |
     |  • Bronze Layer : Raw Append & Audit Schema |
     |  • Silver Layer : Cleaned, Deduped & MERGE  |
     |  • Gold Layer   : Star Schema & Aggregations|
     +----------------------+----------------------+
                            |
            +---------------+---------------+

            |                               |
            v                               v
+-----------------------+       +-----------------------+

| Azure Logic Apps      |       | BI & AI Consumption   |
| • Automated Run       |       | • Databricks SQL      |
|   Summary Emails      |       |   Dashboards          |
|                       |       | • Genie AI Assistant  |
+-----------------------+       +-----------------------+
```

---

## 🛠️ Tech Stack & Azure Services

| Category | Technologies & Services |
| :--- | :--- |
| **Orchestration & Hybrid Ingestion** | Azure Data Factory (ADF), Self-Hosted Integration Runtime (SHIR) |
| **Big Data & Lakehouse Processing** | Azure Databricks, PySpark, Spark SQL, Delta Lake, Unity Catalog |
| **Storage & Databases** | Azure Data Lake Storage Gen2 (ADLS Gen2), Azure SQL Database, On-Premise SQL Server (SSMS) |
| **Security & Governance** | Azure Key Vault (RBAC), Managed Identities, IAM |
| **Monitoring & Alerting** | Azure Logic Apps, Custom SQL Audit & Watermark Framework |
| **BI, AI & DevOps** | Databricks SQL Dashboards, Databricks Genie AI, Git / GitHub (CI/CD) |

---

## ✨ Key Engineering Highlights

1. **Metadata-Driven Dynamic Pipelines:**
   * Designed a centralized control schema (`ctrl`) in **Azure SQL Database** consisting of `table_config`, `watermark`, and `audit_log` tables.
   * Built reusable parent-child pipelines (`PL_MASTER` → `PL_Source_to_Silver_Main` → `PL_Source_to_Inner` → `PL_SILVER_to_GOLD`) capable of onboarding new tables without modifying pipeline code.
2. **Hybrid Cloud Connectivity (SHIR):**
   * Configured **Self-Hosted Integration Runtime (SHIR)** to securely extract on-premise SQL Server data into timestamp-partitioned `.parquet` directories in ADLS Gen2 alongside external CSV feeds.
3. **Incremental Loading & Delta Lake `MERGE` (Upsert):**
   * Implemented watermark-based incremental extraction (`FULL`, `MERGE`, and `APPEND` load types) to minimize compute and storage overhead.
   * Engineered parameterized **PySpark** notebooks using **Delta Lake `MERGE`** operations in the Silver layer to handle late-arriving updates and inserts without record duplication.
4. **Enterprise Security & CI/CD:**
   * Eliminated hardcoded credentials by storing secrets in **Azure Key Vault** with **Role-Based Access Control (RBAC)** and authenticating services via **Managed Identities**.
   * Integrated **GitHub** with both ADF and Databricks for version control and collaborative development.
5. **Automated Alerting & AI/BI Analytics:**
   * Integrated **Azure Logic Apps** via ADF Web Activities to send automated post-run status summary emails detailing table-level success/failure counts and rows written.
   * Modeled Gold-layer **Star Schema (Fact & Dimension)** and clinical summary tables (`patient_360`, `lab_test_trends`) to power interactive **Databricks SQL Dashboards** and **Genie AI** natural-language querying.

---

## 📂 Repository Structure

```text
├── Bronze/                  # PySpark notebooks for Landing -> Bronze ingestion
├── Silver/                  # PySpark notebooks for data cleansing, deduplication & Delta MERGE
├── Gold/                    # PySpark/SQL notebooks for Star Schema & business aggregations
├── Dashboards/              # Exported Databricks AI/BI Dashboard definitions (.lvdash.json)
└── README.md                # Project documentation and architecture overview
```

---

## 🚀 End-to-End Execution Flow
1. **`PL_MASTER`** triggers parallel ingestion pipelines for both `sql_server` (on-premise via SHIR) and `adls_csv` sources using a unified `adf_run_id`.
2. Each table is logged as `IN_PROGRESS` in `ctrl.audit_log`, extracted incrementally using `ctrl.watermark`, and landed in ADLS Gen2 (`/landing/<source>/<table>/<timestamp>/`).
3. Databricks notebooks promote data from **Landing → Bronze → Silver**, updating `ctrl.watermark` and `ctrl.audit_log` (`SUCCESS` / `FAILED` + `records_written`).
4. Once all Silver loads succeed, **`PL_SILVER_to_GOLD`** builds the Gold analytical tables.
5. Finally, an **Azure Logic App** workflow queries `ctrl.audit_log` for the current Run ID and dispatches an automated execution summary email.
