# Healthcare Fraud Detection Dataset - Data Description

This document provides detailed descriptions of all columns in the healthcare fraud detection datasets stored in the Unity Catalog volume:
`/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/`

---

## Dataset Overview

The healthcare fraud detection dataset consists of four related datasets:
1. **Beneficiary Data** (138,556 rows, 25 columns)
2. **Inpatient Claims Data** (40,474 rows, 30 columns)
3. **Outpatient Claims Data** (517,737 rows, 27 columns)
4. **Provider Fraud Labels** (5,410 rows, 2 columns)

---

## 1. Beneficiary Data
**File:** `beneficiary/Train_Beneficiarydata-1542865627584.csv`

This dataset contains demographic and health information about Medicare beneficiaries.

### Columns:

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| **BeneID** | string | Unique identifier for each beneficiary (e.g., BENE11001) |
| **DOB** | date | Date of birth of the beneficiary |
| **DOD** | string | Date of death ("NA" if alive) |
| **Gender** | integer | Gender of the beneficiary (1 = Male, 2 = Female) |
| **Race** | integer | Race code of the beneficiary (1 = White, 2 = Black, 3 = Other, 5 = Hispanic) |
| **RenalDiseaseIndicator** | string | Indicator for renal disease ("0" = No, "Y" = Yes) |
| **State** | integer | State code where the beneficiary resides |
| **County** | integer | County code where the beneficiary resides |
| **NoOfMonths_PartACov** | integer | Number of months covered under Medicare Part A (0-12) |
| **NoOfMonths_PartBCov** | integer | Number of months covered under Medicare Part B (0-12) |
| **ChronicCond_Alzheimer** | integer | Chronic condition: Alzheimer's disease (1 = Yes, 2 = No) |
| **ChronicCond_Heartfailure** | integer | Chronic condition: Heart failure (1 = Yes, 2 = No) |
| **ChronicCond_KidneyDisease** | integer | Chronic condition: Kidney disease (1 = Yes, 2 = No) |
| **ChronicCond_Cancer** | integer | Chronic condition: Cancer (1 = Yes, 2 = No) |
| **ChronicCond_ObstrPulmonary** | integer | Chronic condition: Obstructive pulmonary disease (1 = Yes, 2 = No) |
| **ChronicCond_Depression** | integer | Chronic condition: Depression (1 = Yes, 2 = No) |
| **ChronicCond_Diabetes** | integer | Chronic condition: Diabetes (1 = Yes, 2 = No) |
| **ChronicCond_IschemicHeart** | integer | Chronic condition: Ischemic heart disease (1 = Yes, 2 = No) |
| **ChronicCond_Osteoporasis** | integer | Chronic condition: Osteoporosis (1 = Yes, 2 = No) |
| **ChronicCond_rheumatoidarthritis** | integer | Chronic condition: Rheumatoid arthritis (1 = Yes, 2 = No) |
| **ChronicCond_stroke** | integer | Chronic condition: Stroke (1 = Yes, 2 = No) |
| **IPAnnualReimbursementAmt** | integer | Total inpatient annual reimbursement amount in dollars |
| **IPAnnualDeductibleAmt** | integer | Total inpatient annual deductible amount in dollars |
| **OPAnnualReimbursementAmt** | integer | Total outpatient annual reimbursement amount in dollars |
| **OPAnnualDeductibleAmt** | integer | Total outpatient annual deductible amount in dollars |

---

## 2. Inpatient Claims Data
**File:** `inpatient/Train_Inpatientdata-1542865627584.csv`

This dataset contains claims data for inpatient (hospital admission) services.

### Columns:

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| **BeneID** | string | Beneficiary ID (foreign key to Beneficiary Data) |
| **ClaimID** | string | Unique identifier for each claim (e.g., CLM46614) |
| **ClaimStartDt** | date | Date when the claim period started |
| **ClaimEndDt** | date | Date when the claim period ended |
| **Provider** | string | Provider ID who submitted the claim (e.g., PRV55912) |
| **InscClaimAmtReimbursed** | integer | Insurance claim amount reimbursed in dollars |
| **AttendingPhysician** | string | Physician ID of the attending physician ("NA" if none) |
| **OperatingPhysician** | string | Physician ID of the operating physician ("NA" if none) |
| **OtherPhysician** | string | Physician ID of other physicians involved ("NA" if none) |
| **AdmissionDt** | date | Date of hospital admission |
| **ClmAdmitDiagnosisCode** | string | Diagnosis code at admission (ICD-9 format) |
| **DeductibleAmtPaid** | string | Deductible amount paid by the patient |
| **DischargeDt** | date | Date of hospital discharge |
| **DiagnosisGroupCode** | string | Diagnosis-Related Group (DRG) code |
| **ClmDiagnosisCode_1** | string | Primary diagnosis code (ICD-9 format) |
| **ClmDiagnosisCode_2** | string | Secondary diagnosis code 2 ("NA" if none) |
| **ClmDiagnosisCode_3** | string | Secondary diagnosis code 3 ("NA" if none) |
| **ClmDiagnosisCode_4** | string | Secondary diagnosis code 4 ("NA" if none) |
| **ClmDiagnosisCode_5** | string | Secondary diagnosis code 5 ("NA" if none) |
| **ClmDiagnosisCode_6** | string | Secondary diagnosis code 6 ("NA" if none) |
| **ClmDiagnosisCode_7** | string | Secondary diagnosis code 7 ("NA" if none) |
| **ClmDiagnosisCode_8** | string | Secondary diagnosis code 8 ("NA" if none) |
| **ClmDiagnosisCode_9** | string | Secondary diagnosis code 9 ("NA" if none) |
| **ClmDiagnosisCode_10** | string | Secondary diagnosis code 10 ("NA" if none) |
| **ClmProcedureCode_1** | string | Primary procedure code (CPT/HCPCS format) |
| **ClmProcedureCode_2** | string | Secondary procedure code 2 ("NA" if none) |
| **ClmProcedureCode_3** | string | Secondary procedure code 3 ("NA" if none) |
| **ClmProcedureCode_4** | string | Secondary procedure code 4 ("NA" if none) |
| **ClmProcedureCode_5** | string | Secondary procedure code 5 ("NA" if none) |
| **ClmProcedureCode_6** | string | Secondary procedure code 6 ("NA" if none) |

---

## 3. Outpatient Claims Data
**File:** `outpatient/Train_Outpatientdata-1542865627584.csv`

This dataset contains claims data for outpatient (non-hospital) services.

### Columns:

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| **BeneID** | string | Beneficiary ID (foreign key to Beneficiary Data) |
| **ClaimID** | string | Unique identifier for each claim |
| **ClaimStartDt** | date | Date when the claim period started |
| **ClaimEndDt** | date | Date when the claim period ended |
| **Provider** | string | Provider ID who submitted the claim |
| **InscClaimAmtReimbursed** | integer | Insurance claim amount reimbursed in dollars |
| **AttendingPhysician** | string | Physician ID of the attending physician ("NA" if none) |
| **OperatingPhysician** | string | Physician ID of the operating physician ("NA" if none) |
| **OtherPhysician** | string | Physician ID of other physicians involved ("NA" if none) |
| **ClmDiagnosisCode_1** | string | Primary diagnosis code (ICD-9 format) |
| **ClmDiagnosisCode_2** | string | Secondary diagnosis code 2 ("NA" if none) |
| **ClmDiagnosisCode_3** | string | Secondary diagnosis code 3 ("NA" if none) |
| **ClmDiagnosisCode_4** | string | Secondary diagnosis code 4 ("NA" if none) |
| **ClmDiagnosisCode_5** | string | Secondary diagnosis code 5 ("NA" if none) |
| **ClmDiagnosisCode_6** | string | Secondary diagnosis code 6 ("NA" if none) |
| **ClmDiagnosisCode_7** | string | Secondary diagnosis code 7 ("NA" if none) |
| **ClmDiagnosisCode_8** | string | Secondary diagnosis code 8 ("NA" if none) |
| **ClmDiagnosisCode_9** | string | Secondary diagnosis code 9 ("NA" if none) |
| **ClmDiagnosisCode_10** | string | Secondary diagnosis code 10 ("NA" if none) |
| **ClmProcedureCode_1** | string | Primary procedure code (CPT/HCPCS format) |
| **ClmProcedureCode_2** | string | Secondary procedure code 2 ("NA" if none) |
| **ClmProcedureCode_3** | string | Secondary procedure code 3 ("NA" if none) |
| **ClmProcedureCode_4** | string | Secondary procedure code 4 ("NA" if none) |
| **ClmProcedureCode_5** | string | Secondary procedure code 5 ("NA" if none) |
| **ClmProcedureCode_6** | string | Secondary procedure code 6 ("NA" if none) |
| **DeductibleAmtPaid** | integer | Deductible amount paid by the patient |
| **ClmAdmitDiagnosisCode** | string | Diagnosis code at admission (may be null for outpatient) |

---

## 4. Provider Fraud Labels
**File:** `provider_fraud/Train-1542865627584.csv`

This dataset contains the target variable indicating whether a provider is potentially fraudulent.

### Columns:

| Column Name | Data Type | Description |
|-------------|-----------|-------------|
| **Provider** | string | Unique provider identifier (e.g., PRV51001) |
| **PotentialFraud** | string | Fraud indicator: "Yes" = Potentially fraudulent provider, "No" = Legitimate provider |

---

## Data Relationships

* **BeneID** links the Beneficiary Data to both Inpatient and Outpatient Claims Data
* **Provider** links the Inpatient and Outpatient Claims Data to the Provider Fraud Labels
* **ClaimID** uniquely identifies each claim in both Inpatient and Outpatient datasets

## Key Notes

* **Chronic Conditions:** Encoded as 1 = Yes, 2 = No (inverse of typical 0/1 encoding)
* **Missing Values:** Represented as "NA" in string columns, or null in some cases
* **Date Formats:** All dates are in YYYY-MM-DD format
* **Diagnosis Codes:** Use ICD-9 (International Classification of Diseases, 9th Revision) format
* **Procedure Codes:** Use CPT (Current Procedural Terminology) or HCPCS (Healthcare Common Procedure Coding System) format
* **Dollar Amounts:** All monetary values are in US dollars (integer type)

---

**Generated on:** 2026-08-28  
**Source:** Unity Catalog Volume `/Volumes/healthcare_fraud_grp01/healthcare_bronze/raw_data/`