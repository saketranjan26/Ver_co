# Healthcare Provider Fraud & Claims Analytics
## Databricks Lakehouse Capstone Project

[![Databricks](https://img.shields.io/badge/Databricks-Lakehouse-FF3621?logo=databricks)](https://databricks.com)
[![Delta Lake](https://img.shields.io/badge/Delta_Lake-Enabled-00ADD8)](https://delta.io)
[![Unity Catalog](https://img.shields.io/badge/Unity_Catalog-Governance-4285F4)](https://databricks.com/product/unity-catalog)

---

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Project Objectives](#project-objectives)
- [Datasets](#datasets)
- [Architecture](#architecture)
- [Core Databricks Features](#core-databricks-features)
- [Governance Strategy](#governance-strategy)
- [Gold Layer Deliverables](#gold-layer-deliverables)
- [Dashboards](#dashboards)
- [Project Timeline](#project-timeline)
- [Team Structure](#team-structure)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Usage Guide](#usage-guide)
- [Performance Optimization](#performance-optimization)
- [Contributing](#contributing)

---

## 🎯 Project Overview

This capstone project demonstrates end-to-end implementation of a **Databricks Lakehouse** for healthcare analytics, focusing on fraud detection and claims analysis. The project showcases enterprise-grade data engineering practices including:

- **Medallion Architecture** (Bronze/Silver/Gold layers)
- **Unity Catalog** for centralized governance
- **RBAC & ABAC** for fine-grained access control
- **Delta Lake** for reliable data management
- **Automated Workflows** for orchestration
- **Interactive Dashboards** for business insights

**Domain**: Healthcare Provider Fraud Detection & Claims Cost Analytics

---

## 🎯 Project Objectives

1. **Ingest** CSV datasets from Kaggle using Databricks Auto Loader
2. **Build** Bronze/Silver/Gold data layers following Medallion Architecture
3. **Implement** comprehensive governance over sensitive patient data (PII)
4. **Create** interactive dashboards for compliance, fraud detection, and claims analysis
5. **Automate** end-to-end pipelines using Databricks Workflows
6. **Optimize** query performance using Delta Lake features (Optimize, Z-Order, Vacuum)
7. **Demonstrate** data quality validation using DLT expectations

---

## 📊 Datasets

**Source**: [Healthcare Provider Fraud Detection Analysis](https://www.kaggle.com/datasets/rohitrox/healthcare-provider-fraud-detection-analysis) (Kaggle)

| Dataset | Description | Approximate Size |
| --- | --- | --- |
| **Beneficiary Data** | Patient demographics, chronic conditions, coverage details | `[TBD]` rows |
| **Inpatient Claims** | Inpatient admission claims with diagnosis and procedure codes | `[TBD]` rows |
| **Outpatient Claims** | Outpatient visit claims with diagnosis and procedure codes | `[TBD]` rows |
| **Provider Fraud Labels** | Ground truth labels indicating fraudulent providers | `[TBD]` rows |

**Key Fields**:
- Beneficiary: `BeneID`, `DOB`, `DOD`, `Gender`, `Race`, `State`, `County`, `ChronicConditions`
- Claims: `ClaimID`, `Provider`, `BeneID`, `ClaimStartDt`, `ClaimEndDt`, `InscClaimAmtReimbursed`, `DeductibleAmtPaid`
- Provider: `Provider`, `PotentialFraud` (label)

**Sensitive PII Fields** (subject to masking): `DOB`, `Race`, `Gender`, `State`, `County`

---

## 🏗️ Architecture

### Medallion Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                          GOLD LAYER                              │
│  Business-Ready Analytics & KPIs                                 │
│  • Provider Risk Scorecard                                       │
│  • Patient 360 View                                              │
│  • Claims Cost Fact Table                                        │
│  • Chronic Condition Prevalence                                  │
│  • Fraud Flag Summary                                            │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────────┐
│                         SILVER LAYER                             │
│  Cleaned, Joined, Quality-Validated Data                         │
│  • Beneficiary cleansed                                          │
│  • Claims joined (inpatient + outpatient)                        │
│  • Claims enriched with beneficiary & provider data              │
│  • DLT expectations applied                                      │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │
┌─────────────────────────────────────────────────────────────────┐
│                         BRONZE LAYER                             │
│  Raw Data Ingestion (Auto Loader)                                │
│  • beneficiary_raw                                               │
│  • inpatient_claims_raw                                          │
│  • outpatient_claims_raw                                         │
│  • provider_fraud_raw                                            │
└─────────────────────────────────────────────────────────────────┘
                              ▲
                              │
                    [ CSV Files - Kaggle ]
```

**Layer Details**:

- **Bronze**: Raw ingestion with Auto Loader, no transformations, schema enforcement, audit columns (`_ingestion_timestamp`, `_source_file`)
- **Silver**: Data quality checks, deduplication, type casting, joins between claims/beneficiary/provider, standardized column names
- **Gold**: Business aggregations, KPIs, fraud risk scores, patient cohorts, optimized for analytics and dashboards

---

## 🔧 Core Databricks Features

| Feature | Usage in Project |
| --- | --- |
| **Auto Loader** | Incremental ingestion of CSV files into Bronze layer |
| **Delta Lake** | ACID transactions, time travel, schema evolution |
| **Unity Catalog** | Three-level namespace (`[CATALOG].[SCHEMA].[TABLE]`) |
| **Workflows (Jobs)** | End-to-end pipeline orchestration with dependency management |
| **SQL Warehouse** | Serverless compute for dashboards and ad-hoc analytics |
| **Lakeview Dashboards** | Interactive visualizations for fraud, compliance, and cost |
| **Time Travel** | Audit historical data versions |
| **Optimize & Z-Order** | Performance tuning on frequently filtered columns |
| **Vacuum** | Clean up old file versions to reduce storage costs |
| **DLT Expectations** | Data quality validation rules in pipelines |

---

## 🔐 Governance Strategy

### Unity Catalog Namespace

```
[CATALOG_NAME]              ← To be parameterized
├── bronze
│   ├── beneficiary_raw
│   ├── inpatient_claims_raw
│   ├── outpatient_claims_raw
│   └── provider_fraud_raw
├── silver
│   ├── beneficiary_cleansed
│   ├── claims_unified
│   └── claims_enriched
└── gold
    ├── provider_risk_scorecard
    ├── patient_360
    ├── claims_cost_fact
    ├── chronic_condition_prevalence
    └── fraud_flag_summary
```

### Role-Based Access Control (RBAC)

| Group | Permissions | Scope |
| --- | --- | --- |
| **Admins** | Full access to all layers, catalog management | Catalog-level |
| **Data Engineers** | Read/Write on Bronze & Silver, Read on Gold | Schema-level |
| **Analysts** | Read on Gold layer only | Schema-level |
| **Compliance Officers** | Read on all layers + audit logs | Catalog-level |

**Setup Commands** (to be executed):
```sql
-- Create groups
CREATE GROUP IF NOT EXISTS healthcare_admins;
CREATE GROUP IF NOT EXISTS healthcare_data_engineers;
CREATE GROUP IF NOT EXISTS healthcare_analysts;
CREATE GROUP IF NOT EXISTS healthcare_compliance_officers;

-- Grant permissions
GRANT ALL PRIVILEGES ON CATALOG [CATALOG_NAME] TO `healthcare_admins`;
GRANT SELECT, MODIFY ON SCHEMA [CATALOG_NAME].bronze TO `healthcare_data_engineers`;
GRANT SELECT, MODIFY ON SCHEMA [CATALOG_NAME].silver TO `healthcare_data_engineers`;
GRANT SELECT ON SCHEMA [CATALOG_NAME].gold TO `healthcare_analysts`;
GRANT SELECT ON CATALOG [CATALOG_NAME] TO `healthcare_compliance_officers`;
```

### Attribute-Based Access Control (ABAC)

**Row-Level Security**: Restrict access by state/region
```sql
-- Example: Analysts can only see data from their assigned states
CREATE FUNCTION [CATALOG_NAME].gold.filter_by_state()
RETURNS BOOLEAN
RETURN
  CASE
    WHEN IS_MEMBER('healthcare_admins') THEN TRUE
    WHEN IS_MEMBER('healthcare_compliance_officers') THEN TRUE
    WHEN IS_MEMBER('healthcare_analysts') AND state IN ([USER_ALLOWED_STATES]) THEN TRUE
    ELSE FALSE
  END;

ALTER TABLE [CATALOG_NAME].gold.patient_360
SET ROW FILTER [CATALOG_NAME].gold.filter_by_state ON (state);
```

**Column Masking**: Protect PII fields
```sql
-- Mask Date of Birth (show only year)
CREATE FUNCTION [CATALOG_NAME].gold.mask_dob(dob DATE)
RETURNS STRING
RETURN
  CASE
    WHEN IS_MEMBER('healthcare_admins') THEN CAST(dob AS STRING)
    WHEN IS_MEMBER('healthcare_compliance_officers') THEN CAST(dob AS STRING)
    ELSE CONCAT(YEAR(dob), '-XX-XX')
  END;

-- Mask Gender, Race (show as 'REDACTED')
CREATE FUNCTION [CATALOG_NAME].gold.mask_sensitive_field(field STRING)
RETURNS STRING
RETURN
  CASE
    WHEN IS_MEMBER('healthcare_admins') THEN field
    WHEN IS_MEMBER('healthcare_compliance_officers') THEN field
    ELSE 'REDACTED'
  END;

ALTER TABLE [CATALOG_NAME].gold.patient_360
ALTER COLUMN dob SET MASK [CATALOG_NAME].gold.mask_dob;
ALTER TABLE [CATALOG_NAME].gold.patient_360
ALTER COLUMN gender SET MASK [CATALOG_NAME].gold.mask_sensitive_field;
ALTER TABLE [CATALOG_NAME].gold.patient_360
ALTER COLUMN race SET MASK [CATALOG_NAME].gold.mask_sensitive_field;
```

---

## 🥇 Gold Layer Deliverables

### 1. Provider Risk Scorecard
**Purpose**: Aggregate provider-level metrics for fraud detection

**Columns**:
- `provider_id`
- `total_claims`
- `total_reimbursed_amount`
- `avg_claim_amount`
- `beneficiary_count`
- `high_cost_claims_ratio`
- `fraud_label` (from ground truth)
- `risk_score` (calculated)

### 2. Patient 360
**Purpose**: Comprehensive beneficiary view with demographics and utilization

**Columns**:
- `beneficiary_id`
- `age`
- `gender` (masked)
- `race` (masked)
- `state`
- `chronic_conditions_list`
- `total_claims`
- `total_cost`
- `last_claim_date`

### 3. Claims Cost Fact Table
**Purpose**: Granular claims-level analytics optimized for BI

**Columns**:
- `claim_id`
- `claim_type` (inpatient/outpatient)
- `provider_id`
- `beneficiary_id`
- `claim_start_date`
- `claim_end_date`
- `reimbursed_amount`
- `deductible_paid`
- `diagnosis_codes`
- `procedure_codes`

### 4. Chronic Condition Prevalence
**Purpose**: Population health insights

**Columns**:
- `chronic_condition`
- `beneficiary_count`
- `prevalence_rate`
- `avg_claims_per_patient`
- `avg_cost_per_patient`

### 5. Fraud Flag Summary
**Purpose**: Provider fraud statistics

**Columns**:
- `fraud_status` (Fraudulent/Non-Fraudulent)
- `provider_count`
- `total_claims`
- `total_reimbursed_amount`
- `avg_reimbursed_per_provider`

---

## 📊 Dashboards

### 1. Compliance & Fraud Dashboard
**Audience**: Compliance Officers, Fraud Investigators

**Widgets**:
- Fraud providers by state (map)
- Top 10 high-risk providers (table)
- Fraud vs non-fraud cost comparison (bar chart)
- Reimbursement trends over time (line chart)
- Alerts for anomalous claim patterns

### 2. Provider Performance Dashboard
**Audience**: Healthcare Network Managers

**Widgets**:
- Provider scorecard leaderboard
- Claim volume by provider (bar chart)
- Average claim amount distribution (histogram)
- Provider specialization breakdown (pie chart)

### 3. Claims Cost Dashboard
**Audience**: Finance Team, Actuaries

**Widgets**:
- Total reimbursed amount (KPI card)
- Monthly cost trends (line chart)
- Cost by claim type (inpatient vs outpatient)
- Top diagnosis codes by cost
- Cost distribution by state (map)

### 4. Patient Utilization Dashboard
**Audience**: Population Health Analysts

**Widgets**:
- Chronic condition prevalence (bar chart)
- High utilizers (top 10 patients by claim count)
- Age group distribution (histogram)
- Claims per patient over time (line chart)
- Geographic utilization heatmap

---

## 📅 Project Timeline

### **Week 1**: Foundation & Data Processing

| Day | Tasks | Owner |
| --- | --- | --- |
| **Day 1-2** | • Unity Catalog setup (catalog, schemas, permissions)<br>• Kaggle dataset download & upload to DBFS/Volumes<br>• Auto Loader configuration | All Team |
| **Day 3-4** | • Bronze layer ingestion (all 4 datasets)<br>• Silver layer transformations (cleansing, joins)<br>• DLT pipeline setup with data quality expectations | Ingestion Engineer |
| **Day 5-7** | • Complete Silver layer testing<br>• Initial Gold table development<br>• Data quality validation & testing | Ingestion & Gold Engineers |

### **Week 2**: Governance, Analytics & Automation

| Day | Tasks | Owner |
| --- | --- | --- |
| **Day 8-9** | • Complete Gold layer tables (all 5 deliverables)<br>• SQL Warehouse setup for dashboard queries<br>• Begin dashboard development | Gold & BI Engineers |
| **Day 10-11** | • RBAC group setup & permission grants<br>• ABAC row filters & column masking implementation<br>• Security testing with different user roles | Governance Engineer |
| **Day 12-13** | • Databricks Workflow orchestration<br>• Complete all 4 dashboards<br>• Performance tuning (Optimize, Z-Order, Vacuum) | Orchestration & BI Engineers |
| **Day 14** | • End-to-end testing<br>• Demo preparation<br>• **Final Presentation** | All Team |

---

## 👥 Team Structure

### **Team Member 1**: Ingestion & Bronze/Silver Engineer
**Responsibilities**:
- Configure Auto Loader for incremental CSV ingestion
- Build Bronze layer tables (raw data ingestion)
- Build Silver layer tables (data cleansing, joins, deduplication)
- Implement DLT expectations for data quality
- Write data validation tests

**Key Deliverables**:
- Bronze notebooks/pipelines for all 4 datasets
- Silver transformation notebooks
- DLT pipeline with quality expectations
- Data quality test results

---

### **Team Member 2**: Gold Layer & Analytics Engineer
**Responsibilities**:
- Design and build all 5 Gold tables
- Implement business logic and KPI calculations
- Optimize Gold tables for dashboard performance
- Set up SQL Warehouse for analytics workloads
- Write analytical queries for dashboards

**Key Deliverables**:
- 5 Gold layer tables (Provider Risk, Patient 360, Claims Cost, Chronic Conditions, Fraud Summary)
- Optimized SQL queries for dashboards
- SQL Warehouse configuration
- Documentation of business logic

---

### **Team Member 3**: Governance Engineer
**Responsibilities**:
- Set up Unity Catalog (catalog, schemas, tables)
- Create user groups (Admins, Engineers, Analysts, Compliance)
- Implement RBAC permissions
- Create ABAC row filters and column masking functions
- Test security policies with different user personas
- Document compliance approach

**Key Deliverables**:
- Unity Catalog namespace structure
- User group definitions and permission grants
- Row filter functions
- Column masking functions for PII
- Security testing report

---

### **Team Member 4**: Orchestration & BI Engineer
**Responsibilities**:
- Build Databricks Workflows for end-to-end automation
- Create all 4 interactive Lakeview dashboards
- Implement performance optimization (Optimize, Z-Order, Vacuum)
- Set up scheduling and alerting
- Prepare final demo and documentation

**Key Deliverables**:
- Orchestrated Workflow (Bronze → Silver → Gold)
- 4 Lakeview dashboards
- Performance tuning scripts
- Scheduled job configurations
- Final presentation deck

---

## 🚀 Getting Started

### Prerequisites

- Databricks workspace (AWS/Azure/GCP)
- Unity Catalog enabled
- Cluster/SQL Warehouse access
- Kaggle account (to download datasets)

### Setup Instructions

#### 1. Clone This Repository
```bash
# In Databricks Repos or workspace
git clone [REPOSITORY_URL]
```

#### 2. Download Datasets
```bash
# From Kaggle CLI or manual download
kaggle datasets download -d rohitrox/healthcare-provider-fraud-detection-analysis
```

#### 3. Upload Data to Databricks
```python
# Upload CSVs to Unity Catalog Volume or DBFS
# Target location: [VOLUME_PATH] or dbfs:/FileStore/healthcare_fraud/
```

#### 4. Configure Parameters

Update the following parameters in configuration notebook:

```python
# Configuration Parameters
CATALOG_NAME = "[YOUR_CATALOG_NAME]"  # e.g., "healthcare_lakehouse"
BRONZE_SCHEMA = "bronze"
SILVER_SCHEMA = "silver"
GOLD_SCHEMA = "gold"
SOURCE_PATH = "[YOUR_SOURCE_PATH]"    # e.g., "/Volumes/main/default/healthcare_data/"
CHECKPOINT_PATH = "[YOUR_CHECKPOINT_PATH]"  # for Auto Loader
```

#### 5. Create Unity Catalog Structure
```sql
-- Run in SQL Editor or Notebook
CREATE CATALOG IF NOT EXISTS [CATALOG_NAME];
USE CATALOG [CATALOG_NAME];

CREATE SCHEMA IF NOT EXISTS bronze;
CREATE SCHEMA IF NOT EXISTS silver;
CREATE SCHEMA IF NOT EXISTS gold;
```

#### 6. Set Up User Groups (Admin Only)
```sql
-- Run as workspace admin
CREATE GROUP IF NOT EXISTS healthcare_admins;
CREATE GROUP IF NOT EXISTS healthcare_data_engineers;
CREATE GROUP IF NOT EXISTS healthcare_analysts;
CREATE GROUP IF NOT EXISTS healthcare_compliance_officers;

-- Add users to groups
ALTER GROUP healthcare_admins ADD USER `[user@email.com]`;
-- Repeat for other groups...
```

---

## 📁 Project Structure

```
Capstone_project_team_01/
│
├── README.md                          ← This file
├── config/
│   └── project_config.py              ← Centralized configuration (catalog, schemas, paths)
│
├── notebooks/
│   ├── 01_bronze/
│   │   ├── ingest_beneficiary.py      ← Auto Loader for beneficiary data
│   │   ├── ingest_inpatient_claims.py
│   │   ├── ingest_outpatient_claims.py
│   │   └── ingest_provider_fraud.py
│   │
│   ├── 02_silver/
│   │   ├── cleanse_beneficiary.py     ← Data quality, deduplication
│   │   ├── unify_claims.py            ← Combine inpatient + outpatient
│   │   └── enrich_claims.py           ← Join claims with beneficiary/provider
│   │
│   ├── 03_gold/
│   │   ├── provider_risk_scorecard.py
│   │   ├── patient_360.py
│   │   ├── claims_cost_fact.py
│   │   ├── chronic_condition_prevalence.py
│   │   └── fraud_flag_summary.py
│   │
│   ├── 04_governance/
│   │   ├── setup_unity_catalog.sql    ← Catalog, schema, table DDL
│   │   ├── setup_rbac.sql             ← Groups and permissions
│   │   └── setup_abac.sql             ← Row filters and column masking
│   │
│   └── 05_optimization/
│       ├── optimize_tables.py         ← OPTIMIZE and Z-ORDER commands
│       └── vacuum_tables.py           ← Clean up old file versions
│
├── dlt_pipelines/
│   └── dlt_bronze_to_silver.py        ← Delta Live Tables pipeline (optional)
│
├── workflows/
│   └── end_to_end_pipeline.json       ← Databricks Workflow definition
│
├── dashboards/
│   ├── compliance_fraud_dashboard.lvdash.json
│   ├── provider_performance_dashboard.lvdash.json
│   ├── claims_cost_dashboard.lvdash.json
│   └── patient_utilization_dashboard.lvdash.json
│
├── sql_queries/
│   ├── gold_layer_queries.sql         ← SQL for Gold table creation
│   └── dashboard_queries.sql          ← Pre-built dashboard queries
│
├── tests/
│   ├── test_data_quality.py           ← Unit tests for data validation
│   └── test_transformations.py        ← Tests for Silver/Gold logic
│
└── docs/
    ├── architecture_diagram.png
    ├── data_dictionary.md             ← Field definitions and data types
    ├── governance_policy.md           ← RBAC/ABAC documentation
    └── demo_script.md                 ← Final presentation script
```

---

## 📖 Usage Guide

### Running the Pipeline

#### **Option 1: Manual Execution (Development)**

1. **Bronze Layer**:
   ```python
   # Run each ingestion notebook in notebooks/01_bronze/
   %run ./notebooks/01_bronze/ingest_beneficiary.py
   %run ./notebooks/01_bronze/ingest_inpatient_claims.py
   %run ./notebooks/01_bronze/ingest_outpatient_claims.py
   %run ./notebooks/01_bronze/ingest_provider_fraud.py
   ```

2. **Silver Layer**:
   ```python
   %run ./notebooks/02_silver/cleanse_beneficiary.py
   %run ./notebooks/02_silver/unify_claims.py
   %run ./notebooks/02_silver/enrich_claims.py
   ```

3. **Gold Layer**:
   ```python
   %run ./notebooks/03_gold/provider_risk_scorecard.py
   %run ./notebooks/03_gold/patient_360.py
   %run ./notebooks/03_gold/claims_cost_fact.py
   %run ./notebooks/03_gold/chronic_condition_prevalence.py
   %run ./notebooks/03_gold/fraud_flag_summary.py
   ```

#### **Option 2: Automated Workflow (Production)**

```bash
# Create Databricks Workflow from JSON definition
databricks jobs create --json-file workflows/end_to_end_pipeline.json

# Or use the Databricks UI:
# Workflows → Create Job → Import from JSON
```

**Workflow Structure**:
```
Bronze Ingestion (parallel) → Silver Cleansing (parallel) → Gold Aggregation (parallel) → Optimize & Vacuum
```

---

### Data Quality Validation

```python
# Example DLT Expectations in Silver layer
import dlt
from pyspark.sql.functions import col

@dlt.table(
    name="claims_enriched",
    comment="Claims joined with beneficiary and provider data"
)
@dlt.expect_or_drop("valid_claim_id", "claim_id IS NOT NULL")
@dlt.expect_or_drop("valid_reimbursed_amount", "reimbursed_amount >= 0")
@dlt.expect_or_fail("valid_claim_dates", "claim_start_date <= claim_end_date")
def claims_enriched():
    return (
        spark.read.table(f"{CATALOG_NAME}.silver.claims_unified")
        .join(spark.read.table(f"{CATALOG_NAME}.silver.beneficiary_cleansed"), "beneficiary_id")
    )
```

---

### Querying the Data

```sql
-- Example: Top 10 providers by reimbursed amount
SELECT
  provider_id,
  total_claims,
  total_reimbursed_amount,
  fraud_label,
  risk_score
FROM [CATALOG_NAME].gold.provider_risk_scorecard
ORDER BY total_reimbursed_amount DESC
LIMIT 10;

-- Example: Patients with multiple chronic conditions
SELECT
  beneficiary_id,
  age,
  chronic_conditions_list,
  total_claims,
  total_cost
FROM [CATALOG_NAME].gold.patient_360
WHERE SIZE(chronic_conditions_list) >= 3
ORDER BY total_cost DESC;
```

---

## ⚡ Performance Optimization

### Optimize Commands

```sql
-- Optimize Gold tables with Z-Ordering on frequently filtered columns
OPTIMIZE [CATALOG_NAME].gold.provider_risk_scorecard ZORDER BY (provider_id, fraud_label);
OPTIMIZE [CATALOG_NAME].gold.patient_360 ZORDER BY (state, age);
OPTIMIZE [CATALOG_NAME].gold.claims_cost_fact ZORDER BY (claim_start_date, provider_id);
```

### Vacuum Commands

```sql
-- Clean up files older than 7 days (adjust retention period as needed)
VACUUM [CATALOG_NAME].gold.provider_risk_scorecard RETAIN 168 HOURS;
VACUUM [CATALOG_NAME].gold.patient_360 RETAIN 168 HOURS;
VACUUM [CATALOG_NAME].gold.claims_cost_fact RETAIN 168 HOURS;
```

### Best Practices Applied

- ✅ **Partitioning**: Partition Silver/Gold tables by `claim_date` for time-based queries
- ✅ **Z-Ordering**: Apply on high-cardinality columns used in WHERE clauses
- ✅ **Liquid Clustering**: Consider for Gold tables with multiple filter dimensions
- ✅ **Auto Optimize**: Enable on frequently written tables
- ✅ **Caching**: Use Photon acceleration for dashboard queries
- ✅ **Table Statistics**: Collect statistics for query optimizer

```sql
-- Enable Auto Optimize
ALTER TABLE [CATALOG_NAME].gold.claims_cost_fact
SET TBLPROPERTIES (delta.autoOptimize.optimizeWrite = true, delta.autoOptimize.autoCompact = true);

-- Analyze table for statistics
ANALYZE TABLE [CATALOG_NAME].gold.provider_risk_scorecard COMPUTE STATISTICS FOR ALL COLUMNS;
```

---

## 🤝 Contributing

### Team Collaboration Guidelines

1. **Branch Strategy**:
   - `main`: Production-ready code
   - `dev`: Integration branch
   - Feature branches: `feature/bronze-ingestion`, `feature/gold-layer`, etc.

2. **Code Reviews**:
   - All code must be reviewed by at least one team member
   - Use Databricks Repos for version control

3. **Testing**:
   - Write unit tests for transformation logic
   - Validate data quality before promoting to production

4. **Documentation**:
   - Comment complex logic
   - Update data dictionary with new fields
   - Document assumptions and business rules

---

## 📝 Additional Resources

- [Databricks Medallion Architecture](https://www.databricks.com/glossary/medallion-architecture)
- [Unity Catalog Documentation](https://docs.databricks.com/data-governance/unity-catalog/index.html)
- [Auto Loader Best Practices](https://docs.databricks.com/ingestion/auto-loader/index.html)
- [Delta Lake Performance Tuning](https://docs.databricks.com/delta/optimizations/index.html)
- [Lakeview Dashboards Guide](https://docs.databricks.com/dashboards/index.html)

---

## 📧 Contact

**Project Team**: `[Team Member Names]`  
**Instructor/Mentor**: `[Instructor Name]`  
**Project Duration**: `[Start Date]` - `[End Date]`  
**Presentation Date**: `[Demo Date]`

---

## 📄 License

This project is for educational purposes as part of a Databricks Lakehouse capstone project.

---

**Status**: 🚧 In Progress  
**Last Updated**: `[Date]`