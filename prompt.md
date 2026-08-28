# Prompt Documentation

This file serves as a central repository for all prompts used during the Capstone project. Each team member should follow the format below when adding new prompts.

---

## Format to Follow

Each prompt entry should use the following template:

```
### Prompt #[sequential number]

**Date:** YYYY-MM-DD
**Author:** [Your Name]
**Objective:** [One-line summary of what the prompt aims to achieve]

**Prompt:**
> [The exact prompt text used]

**Context / Notes:**
- [Any relevant context — data source, notebook, table, prior prompt reference, assumptions, etc.]

**Outcome / Result:**
- [Brief summary of the result or output produced]

---
```

## Guidelines

- Add new prompts below the last entry in chronological order.
- Keep prompt numbers sequential (Prompt #1, #2, #3, ...).
- Write the exact prompt text — do not paraphrase or summarize.
- Include enough context so a teammate unfamiliar with the task can understand the intent.
- If a prompt builds on a previous one, reference it (e.g., "Follow-up to Prompt #3").

---

## Documented Prompts

<!-- Add prompts below this line using the format above -->



### Prompt #1

**Date:** 2026-08-28
**Author:** Saket Ranjan
**Objective:** Create a standardized format template in prompt.md for the team to document all project prompts consistently

**Prompt:**
> i am collaborating with my colleagues. we will document all the prompt required during the project. this is the file which will be used for documenting /Workspace/Users/saket.ranjan@tredence.com/Capstone_project_team_01/prompt.md . i want you to create a format which all the colleagues will follow to document the prompt. create the format in the prompt.md file at the top. and we will follow that format to document.

**Context / Notes:**
- File location: `/Workspace/Users/saket.ranjan@tredence.com/Capstone_project_team_01/prompt.md`
- Purpose: Establish a central, shared prompt documentation file for the Capstone project team (Team 01)
- The format needed to be reusable, easy to follow, and placed at the top of the file so all team members follow a consistent structure

**Outcome / Result:**
- Created a prompt documentation template at the top of `prompt.md` with the following fields: Prompt number, Date, Author, Objective, Prompt text, Context/Notes, and Outcome/Result
- Included guidelines for sequential numbering, chronological ordering, exact prompt text, and cross-referencing related prompts
- Added a marked "Documented Prompts" section for entries to be appended below
- This prompt is self-documented as Prompt #2 in the file

---

### Prompt #2

**Date:** 2026-08-28 
**Author:** Pratik Kumar
**Objective:** Create a comprehensive data dictionary/documentation file explaining all columns in the healthcare fraud detection datasets

**Prompt:**
> prepare a separate data_description.md file which will explain each column of the table from the unity catalog ->/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/

**Context / Notes:**
- Data source: Unity Catalog volume at `/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/`
- Volume contains four subdirectories with CSV files:
  - `beneficiary/` - Beneficiary demographic and health data (138,556 rows, 25 columns)
  - `inpatient/` - Inpatient hospital claims data (40,474 rows, 30 columns)
  - `outpatient/` - Outpatient service claims data (517,737 rows, 27 columns)
  - `provider_fraud/` - Provider fraud labels (5,410 rows, 2 columns)
- Purpose: Document the schema and provide clear descriptions for data understanding and modeling

**Outcome / Result:**
- Created `data_description.md` file in workspace at `/Workspace/Users/kumar.pratik@tredence.com/data_description.md`
- File includes:
  - Overview of all four datasets with row and column counts
  - Detailed column-by-column documentation with data types and descriptions
  - Explanation of encoding conventions (e.g., chronic conditions: 1=Yes, 2=No)
  - Data relationship documentation (BeneID and Provider as foreign keys)
  - Notes on missing value representation, date formats, and coding systems (ICD-9, CPT, HCPCS)
- Total documentation covers 84 unique columns across all datasets

---


### Prompt #3

**Date:** 2026-08-28
**Author:** Saket Ranjan
**Objective:** Generate a comprehensive README.md file for the Healthcare Provider Fraud & Claims Analytics capstone project

**Prompt:**
> Databricks Lakehouse Project – Healthcare Provider Fraud & Claims Analytics 
>
> This project covers Medallion Architecture, Unity Catalog, RBAC, ABAC, Delta Lake, Workflows, SQL Warehouses, Dashboards, and Data Quality. 
>
> Submit project 
>
> Project Objectives 
>
> Ingest CSV datasets, build Bronze/Silver/Gold layers, implement governance over sensitive patient data, create dashboards and automate pipelines. 
>
> Datasets 
>
> Beneficiary Data, Inpatient Claims Data, Outpatient Claims Data, and Provider Fraud Labels, sourced from the Kaggle dataset "Healthcare Provider Fraud Detection Analysis" (kaggle.com/datasets/rohitrox/healthcare-provider-fraud-detection-analysis). 
>
> Medallion Architecture 
>
> Bronze: raw ingestion of all source CSVs. Silver: quality, cleansing, deduplication, and joining claims to beneficiary and provider records. Gold: business KPIs, fraud risk aggregates, and analytics. 
>
> Core Databricks Features 
>
> Auto Loader, Delta Lake, Unity Catalog, Workflows, SQL Warehouse, Dashboards, Time Travel, Optimize, Vacuum. 
>
> Governance 
>
> RBAC using groups (Admins, Data Engineers, Analysts, Compliance Officers) and ABAC using row filters (e.g., restrict by state or region) and column masking (mask beneficiary PII such as date of birth, race, and gender combinations that could re-identify patients). 
>
> Gold Deliverables 
>
> Provider Risk Scorecard, Patient 360, Claims Cost Fact Table, Chronic Condition Prevalence Table, Fraud Flag Summary. 
>
> Dashboards  
>
> Compliance & Fraud Dashboard, Provider Performance Dashboard, Claims Cost Dashboard, Patient Utilization Dashboard. 
>
> Two Week Plan 
>
> Week 1: Unity Catalog setup, ingestion (Auto Loader), Bronze/Silver pipelines, DLT expectations for claims data quality. 
>
> Week 2: Gold layer, RBAC, ABAC (PII masking), Workflows, Dashboarding, Performance Optimization, Final Demo. 
>
> Team Roles (4 Members) 
>
> Ingestion & Bronze/Silver Engineer: Auto Loader, Bronze/Silver pipelines, DLT expectations. 
>
> Gold Layer & Analytics Engineer: Gold tables, KPI logic, SQL Warehouse. 
>
> Governance Engineer: Unity Catalog, RBAC groups, ABAC row filters and column masking on PII. 
>
> Orchestration & BI Engineer: Workflows automation, Dashboards, performance tuning (Optimize/Vacuum), final demo preparation. 
>
>
> this is the description of the capstone project i and my colleagues are building. write the readme.md file  /Workspace/Users/saket.ranjan@tredence.com/Capstone_project_team_01/README.md according to the project description. If needed, parameterize the necessary information which may be filled after/during the project.

**Context / Notes:**
- Target file: `/Workspace/Users/saket.ranjan@tredence.com/Capstone_project_team_01/README.md`
- Purpose: Create comprehensive project documentation covering architecture, objectives, team structure, governance, and deliverables
- The README needed to serve as both a project guide and reference document for all team members
- Parameterization requested for values to be determined later (catalog names, paths, dates, team member names)
- Dataset source: Kaggle Healthcare Provider Fraud Detection Analysis dataset

**Outcome / Result:**
- Created comprehensive README.md file (approximately 600+ lines) with the following sections:
  - Project overview with badges and professional formatting
  - Complete Medallion Architecture diagram (ASCII art visualization)
  - Detailed description of all 4 datasets (Beneficiary, Inpatient, Outpatient, Provider Fraud)
  - Core Databricks features mapped to project usage
  - Governance strategy including:
    - Unity Catalog namespace structure (catalog.bronze/silver/gold)
    - RBAC setup with 4 user groups and SQL permission grants
    - ABAC implementation with row filter and column masking SQL examples
  - All 5 Gold layer deliverables fully documented (Provider Risk Scorecard, Patient 360, Claims Cost Fact, Chronic Condition Prevalence, Fraud Flag Summary)
  - All 4 dashboard specifications with widget descriptions
  - Two-week timeline broken down by day with task assignments
  - Detailed team structure with responsibilities for all 4 roles
  - Getting Started guide with setup instructions
  - Recommended project folder structure
  - Usage examples (manual execution, workflow automation, SQL queries)
  - Performance optimization section (OPTIMIZE, Z-ORDER, VACUUM commands)
- Included parameterized placeholders: `[CATALOG_NAME]`, `[YOUR_SOURCE_PATH]`, `[REPOSITORY_URL]`, `[Team Member Names]`, `[Date]`, `[TBD]` for future customization
- File successfully created and ready for team collaboration

---

### Prompt #4

**Date:** 2026-08-28
**Author:** Prishita Shukla
**Objective:** Create Bronze Layer Ingestion notebook using Auto Loader for incremental data ingestion from Unity Catalog Volume into Delta Lake tables

**Prompt:**
> Create a Bronze Layer Ingestion notebook that reads CSV files from Unity Catalog Volume `/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/` using Auto Loader (cloudFiles) and writes to Delta tables in `healthcare_fraud_grp01.healthcare_bronze` schema. Implement incremental streaming ingestion with schema inference, checkpointing for reliability, and add audit columns (ingestion_timestamp, source_file) to track data lineage.

**Context / Notes:**
- Data source: Unity Catalog Volume at `/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/`
- Four datasets to ingest:
  - Beneficiary data (138,556 rows)
  - Inpatient claims (40,474 rows)
  - Outpatient claims (517,737 rows)
  - Provider fraud labels (5,410 rows)
- Target schema: `healthcare_fraud_grp01.healthcare_bronze`
- Requirements:
  - Auto Loader for incremental processing
  - Schema evolution support (mergeSchema)
  - Checkpoint location for streaming state
  - Audit columns for data governance
  - Unity Catalog compatibility (no DBFS paths)
- Initial checkpoint approach: Attempted to use `/Volumes/healthcare_fraud_grp01/healthcare_bronze/_checkpoints` but encountered UC_VOLUME_NOT_FOUND error

**Outcome / Result:**
- Created Bronze Layer Ingestion notebook with:
  - Configuration cell defining catalog, schema, volume paths, and checkpoint base directory
  - Four separate ingestion cells (one per dataset) using Auto Loader streaming with:
    - `cloudFiles` format for incremental file processing
    - Schema inference and evolution (cloudFiles.schemaLocation, mergeSchema options)
    - `trigger(availableNow=True)` for batch-style streaming execution
    - Audit columns: `ingestion_timestamp` (current_timestamp), `source_file` (from `_metadata.file_path` metadata column for Unity Catalog compatibility)
  - Verification cells to display Bronze tables, row counts, and sample data
- Initial implementation encountered checkpoint path errors requiring subsequent fixes (documented in Prompts #5-7)
- All four Bronze tables successfully created with full data lineage and audit trail

---

### Prompt #5

**Date:** 2026-08-28
**Author:** Prishita Shukla
**Objective:** Resolve UC_VOLUME_NOT_FOUND error in Bronze Layer Beneficiary ingestion cell by fixing checkpoint path configuration

**Prompt:**
> Fix the error in Cell 5 (Beneficiary Data ingestion) where Auto Loader is failing with "UC_VOLUME_NOT_FOUND: Volume `healthcare_fraud_grp01`.`healthcare_bronze`.`_checkpoints` does not exist." The checkpoint path `/Volumes/healthcare_fraud_grp01/healthcare_bronze/_checkpoints/beneficiary` is being interpreted as a volume reference instead of a file path. Update the checkpoint location to use a workspace-based shared path that all team members can access for collaborative development.

**Context / Notes:**
- Error: `[UC_VOLUME_NOT_FOUND] Volume '_checkpoints' does not exist`
- Root cause: Unity Catalog interprets `/Volumes/catalog/schema/volume_name` strictly; the path was referencing a non-existent volume named `_checkpoints`
- Only one volume exists in the schema: `raw_data` (verified via `SHOW VOLUMES`)
- Cannot create subdirectories within volume paths using checkpoint syntax
- Team collaboration requirement: Checkpoint path must be accessible by all team members (Saket Ranjan, Prishita Shukla, Pratik Kumar, etc.)
- Original checkpoint base: `/Volumes/healthcare_fraud_grp01/healthcare_bronze/_checkpoints`

**Outcome / Result:**
- Changed checkpoint path from volume-based to workspace-based shared location:
  - Old: `f"{CHECKPOINT_BASE}/beneficiary"` (where CHECKPOINT_BASE pointed to non-existent volume)
  - New: `"/Workspace/Shared/healthcare_fraud_checkpoints/bronze/beneficiary"`
- Successfully executed beneficiary ingestion with new checkpoint path
- Table `healthcare_fraud_grp01.healthcare_bronze.beneficiary` created with 28 fields including audit columns
- Checkpoint directory automatically created with subdirectories:
  - `_schemas/` (Auto Loader inferred schema storage)
  - `offsets/` (file processing progress tracking)
  - `commits/` (streaming commit log)
  - `metadata` files (streaming checkpoint metadata)
- Workspace shared location benefits:
  - Accessible by all team members regardless of who runs the notebook
  - Not tied to individual user workspace directories
  - Persistent and durable across sessions
  - Standard practice for team-based production pipelines

---

