## NextGen Outback powered by the PCORnet Common Data Model

The NextGen Outback is a clinical data repository that stages data from electronic health records, billing systems, registries and other resources such as genomic results. This data is then transformed into the non-proprietary [PCORnet Common Data Model](https://pcornet.org/data/) that is aligned with terminology standards to allow you to conduct multicenter research studies and advance reproducible research. By developing against the PCORnet CDM you can then disseminate your analyses or study inclusion criteria across regional and national research networks. Depending on your research protocol, we can provide access to de-identified, limited data sets or identifiable data and can conduct privacy preserving record linkage. We can also integrate additional data from current source systems or stage data sources from your research program (BYOD).


*** 

# CDM Core Tables
## Demographic
The DEMOGRAPHIC table contains one record per patient. The most recently available information should be populated for BIRTH_DATE, SEX, and other characteristics. If these attributes have been updated in the patient record, use the most recent value.

### Columns: 
* Patid
* Birth_date
* Birth_time
* Sex
* Sexual_orientation
* Gender_identity
* Hispanic
* Race
* Biobank_flag
* Pat_pref_language_spoken
* Raw_sex
* Raw_sexual_orientation
* Raw_gender_identity
* Raw_hispanic
* Raw_race
* Raw_pat_pref_language_spoken

## Enrollment
The ENROLLMENT table contains one record per unique combination of PATID, ENR_START_DATE, and ENR_BASIS. 
### Guidance: 
* For partners that do not have insurance-based enrollment information for some of their patients, other approaches can be used to identify periods during which complete medical capture is expected.
* Members with medical insurance coverage, with or without drug coverage, or should be included. If a patient has both medical and drug coverage, create the appropriate enrollment records for each.
* A break in insurance coverage of at least one day or a change in the chart abstraction flag should generate a new record.
* The ENROLLMENT table provides an important analytic basis for identifying periods during which medical care should be observed, for calculating person-time, and for inferring the meaning of unobserved care (i.e., if care is not observed, it likely did not happen). The most recently available information should be populated for BIRTH_DATE, SEX, and other characteristics. If these attributes have been updated in the patient record, please use the most recent value.

### Columns: 
* Patid
* Enr_start_date
* Enr_end_date
* Chart
* Enr_basis
* Raw_chart
* Raw_basis

## Encounter
The ENCOUNTER table contains one record per unique encounter. 
### Guidance: 
* Each ENCOUNTERID will generally reflect a unique combination of PATID, ADMIT_DATE, PROVIDERID and ENC_TYPE.
* Every diagnosis and procedure recorded during the encounter should have a separate record in the DIAGNOSIS or PROCEDURES Tables.
* Multiple visits to the same provider on the same day may be considered one encounter, especially if defined by a reimbursement basis; if so, the ENCOUNTER record should be associated with all diagnoses and procedures that were recorded during those visits.
* Visits to different providers for different encounter types on the same day, however, such as a physician appointment that leads to a hospitalization, would generally correspond to multiple encounters within the ENCOUNTER table.
* Rollback or voided transactions and other adjustments should be processed before populating this table.
* Although “Expired” is represented in both DISCHARGE_DISPOSITION and DISCHARGE_STATUS, this overlap represents the reality that both fields are captured in hospital data systems but with variation in how each field is populated.
* Do not include scheduled encounters.
* Partners should ensure that “administrative” encounters (e.g., e-mail, phone, documentation-only), are coded to the appropriate encounter type, which is typically “OA” for outpatient visits.

### Columns:
* Patid
* Encounterid
* Admit_date
* Admit_time
* Discharge_date
* Discharge_time
* Providerid
* Facility_location
* Enc_type
* Facilityid
* Discharge_disposition
* Discharge_status
* Drg
* Drg_type
* Admitting_source
* Payer_type_primary
* Payer_type_secondary
* Facility_type
* Raw_siteid
* Raw_enc_type
* Raw_discharge_disposition
* Raw_discharge_status
* Raw_drg_type
* Raw_admitting_source
* Raw_facility_type
* Raw_payer_type_primary
* Raw_payer_name_primary
* Raw_payer_id_primary
* Raw_payer_type_secondary
* Raw_payer_name_secondary
* Raw_payer_id_secondary

## Diagnosis
The DIAGNOSIS table contains one record per DIAGNOISID.
### Guidance: 
* This table should capture all uniquely recorded diagnoses for all encounters, with the exception of problem list entries. If partners have access to multiple versions of each diagnosis within a given encounter (e.g., admitting, interim, final), the preference is to prioritize final or discharge diagnoses. A value should be specified in DX_SOURCE to indicate the classification of the diagnosis.
* Diagnoses from problem lists will be captured in the CONDITION table.
* If a patient has multiple diagnoses associated with one encounter, then there would be one record in this table for each diagnosis.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the diagnoses loaded from the non-billing system (e.g., the EHR) represents completely the diagnosis data available from the billing system. Data from these different streams have different analytical utility so there is a benefit to including both if available.
* Diagnoses are often only related to the treatment of the patient during the specific encounter. Chronic conditions that are not be pertinent to the treatment of a specific encounter, for example, would not be expected to be present.
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, DX_TYPE should be populated as “Other” and the local value stored in DX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Partners should continue to populate ADMIT_DATE, even if they are populating DX_DATE. Analyses may leverage either date, or both. DX_DATE can be particularly useful for identifying diagnoses or conditions that might have developed over the course of a long inpatient encounter
### Columns:
* Diagnosisid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Dx
* Dx_type
* Dx_source
* Dx_origin
* Pdx
* Dx_poa
* Raw_dx
* Raw_dx_type
* Raw_dx_source
* Raw_pdx
* Raw_dx_poa
* Dx_date

## Procedures
## Vital
## Dispensing
## Lab Result CM
## Condition 
## Pro CM
## PCORnet TRial
## Death
## Death Cause
## Med admin 
## Provider
## Obs Clin
## Obs Gen
## Hash Token
## LDS Address History
## Immunization
## Harvest
## Lab History 