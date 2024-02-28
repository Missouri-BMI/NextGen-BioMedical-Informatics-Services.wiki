## NextGen Outback powered by the PCORnet Common Data Model (CDM)

The NextGen Outback is a clinical data repository that stages data from electronic health records, billing systems, registries and other resources such as genomic results. This data is then transformed into the non-proprietary [PCORnet Common Data Model](https://pcornet.org/data/) that is aligned with terminology standards to allow you to conduct multicenter research studies and advance reproducible research. By developing against the PCORnet CDM you can then disseminate your analyses or study inclusion criteria across regional and national research networks. Depending on your research protocol, we can provide access to de-identified, limited data sets or identifiable data and can conduct privacy preserving record linkage. We can also integrate additional data from current source systems or stage data sources from your research program (BYOD).


*** 

# CDM Core Tables
## Demographic
The DEMOGRAPHIC table contains one record per patient.
### Guidance: 
* The most recently available information should be populated for BIRTH_DATE, SEX, and other characteristics. 
* If these attributes have been updated in the patient record, use the most recent value.
### Columns: 
# Table Completeness Data

| COLUMN_NAME                  | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|------------------------------|-----------|-------------------------|
| PATID                        | TEXT      | 100                     |
| BIRTH_DATE                   | DATE      | 99.6                    |
| BIRTH_TIME                   | TIME      | 99.6                    |
| SEX                          | TEXT      | 99.26                   |
| SEXUAL_ORIENTATION           | TEXT      | 0                       |
| GENDER_IDENTITY              | TEXT      | 0                       |
| HISPANIC                     | TEXT      | 51.38                   |
| RACE                         | TEXT      | 68.45                   |
| BIOBANK_FLAG                 | TEXT      | 0                       |
| PAT_PREF_LANGUAGE_SPOKEN     | TEXT      | 47.56                   |
| RAW_SEX                      | TEXT      | 99.6                    |
| RAW_SEXUAL_ORIENTATION       | TEXT      | 0                       |
| RAW_GENDER_IDENTITY          | TEXT      | 0                       |
| RAW_HISPANIC                 | TEXT      | 51.38                   |
| RAW_RACE                     | TEXT      | 68.45                   |
| RAW_PAT_PREF_LANGUAGE_SPOKEN | TEXT      | 48.4                    |


## Enrollment
### Guidance: 
* For partners that do not have insurance-based enrollment information for some of their patients, other approaches can be used to identify periods during which complete medical capture is expected.
* Members with medical insurance coverage, with or without drug coverage, or should be included. If a patient has both medical and drug coverage, create the appropriate enrollment records for each.
* A break in insurance coverage of at least one day or a change in the chart abstraction flag should generate a new record.
* The ENROLLMENT table provides an important analytic basis for identifying periods during which medical care should be observed, for calculating person-time, and for inferring the meaning of unobserved care (i.e., if care is not observed, it likely did not happen). The most recently available information should be populated for BIRTH_DATE, SEX, and other characteristics. If these attributes have been updated in the patient record, please use the most recent value.
### Columns: 
| Field | Data Completeness |
|-------|------------------|
| Patid |                  |
| Enr_start_date |                  |
| Enr_end_date |                  |
| Chart |                  |
| Enr_basis |                  |
| Raw_chart |                  |
| Raw_basis |                  |

## Encounter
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
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Vital
### Guidance: 
* The deprecation of the VITAL table has been postponed. Partners should continue to populate VITAL with the relevant observations. Vital measures can also be stored in OBS_CLIN.
* This table includes measurements recorded in both healthcare and non-healthcare settings.
* The VITAL table contains one record per result/entry. Multiple measurements may exist in source data (for example, 3 blood pressure readings on the same day); in this case, each measurement would be a separate record. If multiple vitals are collected at the same time (e.g., height, weight and blood pressure recorded at the start of an encounter), it is permissible to store these values in a single record. This table should be populated with all available measures, with the possible exception(s) noted below.
* If a partner has access to vital signs that are sourced from a device feed, they should make an assessment about data volume before including these measures, particularly if multiple readings per day are present for a large percentage of their population. Measures should not be averaged or aggregated.
* For healthcare device data sources: If multiple readings are available and the volume of data is judged by the data partner to be too burdensome for inclusion, using the set of values that were recorded directly in the medical record is preferred over any algorithmic selection process.
* For personal device data sources: If multiple readings are available and the volume of data is judged by the data partner to be too high for inclusion, the project/study leadership should define a method for selecting individual measurements. 
### Columns: 
* Patid
* Encounterid
* Measure_date
* Measure_time
* Vital_source
* Ht
* Wt
* Diastolic
* Systolic
* Original_bmi
* Bp_position
* Smoking
* Tobacco
* Tobacco_type
* Raw_vital_source
* Raw_ht
* Raw_wt
* Raw_diastolic
* Raw_systolic
* Raw_bp_position
* Raw_smoking
* Raw_tobacco
* Raw_tobacco_type
* Vitalid

## Dispensing
### Guidance: 
* Each record represents an outpatient pharmacy dispensing.
* This domain is commonly available in claims data, but may not be available in many EHR data sources.
* Dispensing records are different from medication orders or prescribing records, data from medication administration activities, as well as the medication reconciliation of the active medication list.
* Administered medications should NOT be stored in this table. They should be stored in the MED_ADMIN table. Evidence of medications administered in outpatient settings, such as infusions given in medical practices, or those administered in an inpatient setting may be present in the PROCEDURES table if that level of detail is available in the source procedure data.
* Rollback transactions and other adjustments that are indicative of a dispensing being canceled or not picked up by the member should be processed (removed) before populating this table. This may be handled differently by Data Partners and may be affected by billing cycles.
* In the uncommon situation where one NDC is dispensed more than once for a given patient on a given day, it is acceptable to combine the values from the multiple dispensings for days supply and number of units.
### Columns: 
* Dispensingid
* Patid
* Prescribingid
* Dispense_date
* NDC
* Dispense_source
* Dispense_sup
* Dispense_amt
* Dispense_dose_disp
* Dispense_dose_disp_unit
* Dispense_route
* Raw_ndc
* Raw_dispense_dose_disp
* Raw_dispense_dose_disp_unit
* Raw_dispense_route

## Lab Result CM
### Guidance: 
* Only records with actual lab results should be included in this table. If the result suggests that the test was run (e.g., result is "borderline" or "inconclusive") include it. But if the test is not resulted for any reason (specimen not sufficient, patient did not show), then do not include it.
* If lab results are stored using local or custom codes, partners should ensure that the assigned LOINC code has been validated by a subject matter expert or similar process
* If a LOINC code is available for a given result, the LAB_LOINC field should be populated. If a LOINC code is available for the order, that value can be used to populate the LAB_PX field. Note that one order can correspond to many different results. Each result should have its own record in the LAB_RESULT_CM table. If the same LOINC code is used to populate both the order and the result, partners should ensure that the LAB_LOINC field is populated.
* Inclusion of additional lab results -Partners should include all available laboratory results within their LAB_RESULT_CM table. If the result has a validated LOINC code, the LAB_LOINC field should be populated. Otherwise, the LAB_LOINC field should be blank. The RAW_LAB_NAME field can be used to keep track of the various lab results until the appropriate LOINC code is assigned. Lab results beyond the 11 originally included in the PCORnet CDM are being requested in order to establish a denominator of potentially available lab results. Over time, the number of unmapped results is expected to decrease. Results for labs performed as a service for outside institutions do not need to be included. Results from external vendors (e.g., LabCorp, Quest) should be included when available.
* Clinical LOINC Concepts – Only include Laboratory LOINC concepts in this table. Do not include clinical LOINC concepts (e.g., EKG results). These records may be stored in the OBS_CLIN table.
* Standing orders - Partners should populate the date fields to the best of their ability. For results that are tied to standing laboratory orders, even if LAB_ORDER_DATE reflects the date of the original standing order, SPECIMEN_DATE and/or RESULT_DATE would be expected to correspond to the time when the sample was collected/resulted. Analyses will take both dates into consideration.
* Units of measure – A given LOINC code may have many acceptable units of measure. If the RESULT_UNIT field is not populated, it may not be possible to use a result analytically.
* Verifying LOINC mappings – At most health systems, laboratory results are typically not associated with a LOINC code at the time they are generated but are assigned a code after the fact. In order to verify that the LOINC code has been appropriately assigned, the PCORnet Coordinating Center will verify that the metadata associated with the result, such as SPECIMEN_SOURCE and RESULT_UNIT, are valid options. Partners should ensure that these fields are populated. Do not derive these values based on metadata associated with the selected LOINC code.
* Titers – titer results that are returned as ratios (e.g., 1:4) should be stored in the RESULT_QUAL field even if these ratios are not explicitly enumerated in the QUAL valueset. Beginning in CDMv6.1, data model conformance checks for RESULT_QUAL will include the enumerated list and text strings of [X]:[Y] as acceptable values.
### Columns: 
* Lab_result_cm_id
* Patid
* Encounterid
* Specimen_source
* Lab_loinc
* Lab_result_source
* Lab_loinc_source
* Priority
* Result_loc
* Lab_px
* Lab_px_type
* Lab_order_date
* Specimen_date
* Specimen_time
* Result_date
* Result_time
* Result_qual
* Result_snomed
* Result_num
* Result_modifier
* Result_unit
* Norm_range_low
* Norm_modifier_low
* Norm_range_high
* Norm_modifier_high
* Abn_ind
* Raw_lab_name
* Raw_lab_code
* Raw_panel
* Raw_result
* Raw_unit
* Raw_order_dept
* Raw_facility_code

## Condition 
### Guidance: 
* This table includes both healthcare and non-healthcare settings.
* Rollback or voided transactions and other adjustments should be processed (removed) before populating this table.
* These records should NOT be duplicated in the DIAGNOSIS table.
### Columns: 
* Conditionid
* Patid
* Encounterid
* Report_date
* Resolve_date
* Onset_date
* Condition_status
* Condition
* Condition_type
* Condition_source
* Raw_condition_status
* Raw_condition
* Raw_condition_type
* Raw_condition_source

## Pro CM
### Guidance: 
* This version of the PRO_CM table is not optimized for representational efficiency. Certain values will be duplicated across records, and many fields will be blank for certain records. Over time, the structure of this table is expected to evolve as PCORnet better defines the analytical use of PROs across the network. Until then, this table has been defined to support the broadest range of possible use cases at the expense of representational efficiency.
* The PRO_CM table can be used to store both individual item-level responses, as well as the overall score for the measure/instrument. Each item response will be stored in an individual record. Measure/instrument scores can be stored along with the item-level responses that are associated with that measure (where available). See the figure below for an example of how to populate this table.
* If partners are populating PRO item responses or measure scores and are unsure of the PRO_ITEM_NAME, PRO_ITEM_LOINC, PRO_MEASURE_NAME and/or PRO_MEASURE_LOINC, they should populate PRO_ITEM_FULLNAME and PRO_MEASURE_FULLNAME instead. These fields can be considered analogous to RAW fields.
* For the PRO_CM fields with variable field lengths, partners should choose an appropriate field length based on the characteristics of the data are loading into the table. As we use these tables analytically as part of PCORnet studies, we will determine whether it is more efficient to define specific field lengths.
* If a patient completes a survey, but skips a question, create a record in the PRO_CM table as you would for other items in the survey (i.e., include the appropriate date/time fields and other relevant metadata). Then leave PRO_RESPONSE_TEXT and PRO_RESPONSE_NUM blank, as these fields are not required. Do not create empty records if the patient did not actually see the question.
* The PRO_CM table can be used to store the results from questionnaires where the provider or caregiver are providing their interpretation or assessment of the patient’s status. Despite the name, it is not restricted solely to patient-reported outcomes. The table is designed to represent survey-type responses. General observations about patients, however, like pain scores recorded in an inpatient or surgical setting, should be stored in the OBS_CLIN table. See General Guidance #15 for additional details or contact the DRN OC with questions.
* In general, patient-reported social determinants of health (e.g., food instability) would be expected to be found in this table. However, if partners who are participating in initiatives like the National COVID Cohort Collaborative have already loaded those records into OBS_GEN, it is acceptable for them to remain there.
* For responses that can be represented as either a number or a text (e.g., a numeric value of 2 corresponds to “rarely” in a value set), the expectation is to store whatever is recorded in the source system. Both should be populated if present, but partners are not expected to derive the other if not. If values are represented based on a sequence number, store the actual value, not the sequence number.
### Columns: 
* Patid
* Encounterid
* Pro_cm_id
* Pro_loinc
* Pro_date
* Pro_time
* Pro_type
* Pro_item_name
* Pro_item_loinc
* Pro_response_text
* Pro_response_num
* Pro_method
* Pro_mode
* Pro_cat
* Pro_item_version
* Pro_measure_name
* Pro_measure_seq
* Pro_measure_score
* Pro_measure_theta
* Pro_measure_scaled_tscore
* Pro_measure_standard_error
* Pro_measure_count_scored
* Pro_measure_loinc
* Pro_measure_version
* Pro_item_fullname
* Pro_item_text
* Pro_measure_fullname
* Pro_source

## PCORnet Trial
### Guidance: 
* Partners may use the PCORNET_TRIAL table to maintain mappings between PCORnet CDM PATIDs and external trial or study IDs.
* Partners wishing to use this table will need to register their TRIALID with the DRN OC. Please contact the DRN OC if you plan to utilize this table.
* TRIALIDs that start with “PT_” and “PS_” are reserved for PCORnet Trials and PCORnet Studies. Partners should refrain from using TRIALIDs that start with these characters. 
* One patient participating in multiple trials or studies will have multiple records
* Each PCORnet trial or study will define its parameters for study or trial participation, and will provide study-specific instructions on how to populate the fields in this table.
* Patients who decline to participate in a trial or study or do not meet eligibility criteria should not be included in this table
* Patients who enroll in a trial or study but later withdraw should be included in this table, with a date in the TRIAL_WITHDRAW_DATE field. 
* In most cases, trials will be expected to have a trial database that is separate from the CDM
* Randomization assignment is not included in this table due to the potential for unblinding.
* PATID is not generally appropriate for use as a PARTICIPANTID because it is not disambiguated across networks.
### Columns: 
* Patid
* Trialid
* Participantid
* Trial_siteid
* Trial_enroll_date
* Trial_end_date
* Trial_withdraw_date
* Trial_invite_code

## Death
The DEATH table contains one record per unique combination of PATID and DEATH_SOURCE.
### Guidance: 
* One patient may potentially have multiple records in this table because their death may be reported by different sources.
* Deaths represented in the ENCOUNTER.DISCHARGE_DISPOSITION and ENCOUNTER.DISCHARGE_STATUS would generally be expected to be present in this table (see field-level guidance for DEATH.DEATH_SOURCE).
### Columns: 
* Patid
* Death_date
* Death_date_impute
* Death_source
* Death_match_confidence

## Death Cause
The DEATH_CAUSE table contains one record per unique combination of PATID, DEATH_CAUSE, DEATH_CAUSE_CODE, DEATH_CAUSE_TYPE, and DEATH_CAUSE_SOURCE.
### Guidance: 
* When legacy data have conflicting reports, please make a local determination as to which to use. There is typically a 1-2 year lag in death registry data.
### Columns: 
* Patid
* Death_cause
* Death_cause_code
* Death_cause_type
* Death_cause_source
* Death_cause_confidence

## Med admin 
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* If a medication cannot be mapped to RxNorm or NDC, it should still be present and RAW_MEDADMIN_NAME should be populated.
* Only include administrations that were actually delivered to the patient, if that level of specificity is available in the source system.
* Patient-reported medication administrations are not within the scope of this table.
* See Reference Table 4 for the ordering strategy for RxNorm Term Types.
* Do not populate CDM fields with information derived from the RXCUI (e.g., MEDADMIN_DOSE_ADMIN). Populate fields only if data are captured in the source system as a discrete value.
* Populate records with the RXCUI as it existed at the time the order was entered, even if the RXCUI is no longer active. Do not attempt to update inactive RXCUIs with a more recent value.
* If a medication mixture contains multiple RXCUIs (e.g., inpatient mixture), each individual medication from the order set should be included as an individual record with a unique MEDADMINID. Each individual medication is expected to have a unique dose.
* ENCOUNTERID is expected to be present for records in the MED_ADMIN table.
* For administrations where the amount ordered is listed as a rate (e.g., infusions), if the DOSE/DOSE_UNIT values are specified as a rate, and those fields are stored discretely in your EHR, populate the relevant CDM fields. Assuming that START_DATE/START_TIME and STOP_DATE/STOP_TIME are also populated, it will be possible to compute the rate analytically. Otherwise, leave blank.
### Columns: 
* Medadminid
* Patid
* Encounterid
* Prescribingid
* Medadmin_providerid
* Medadmin_start_date
* Medadmin_start_time
* Medadmin_stop_date
* Medadmin_stop_time
* Medadmin_type
* Medadmin_code
* Medadmin_dose_admin
* Medadmin_dose_admin_unit
* Medadmin_route
* Medadmin_source
* Raw_medadmin_med_name
* Raw_medadmin_code
* Raw_medadmin_dose_admin
* Raw_medadmin_dose_admin_unit
* Raw_medadmin_route

## Provider
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Obs Clin
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Obs Gen
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Hash Token
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## LDS Address History
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Immunization
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Harvest
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx

## Lab History 
The PROCEDURES table contains one record per PROCEDURESID. 
### Guidance: 
* This table should capture all uniquely recorded procedures for all encounters, including office or evaluation and management visits, diagnostic testing, laboratory test orders, medication administrations, or other services rendered by a clinician.
* If a patient has multiple procedures ordered during one encounter, then there would be one record in this table for each procedure.
* ENCOUNTERID should be populated for DIAGNOSIS and PROCEDURES. The definitions of the DIAGNOSIS and PROCEDURES tables are dependent upon a healthcare context; therefore, the encounter basis is necessary and the ENCOUNTERID, PROVIDERID, ENCOUNTER_TYPE, and ADMIT_DATE from the associated ENCOUNTER record should be included. While not desirable, a low percentage of orphan records is permissible to accommodate instances in which the associated ENCOUNTER details are missing from the source data.
* Data in this table are expected to be from healthcare-mediated processes and reimbursement drivers, including technical/facility billing, professional billing and other data streams. Do not omit billing data unless it is unavailable from the source system or the partner is certain that the procedures loaded from the non-billing system (e.g., the EHR) represents completely the procedure data available from the billing system
* If a local vocabulary is used, but cannot be mapped to a standard vocabulary such as ICD-9-CM, PX_TYPE should be populated as “Other” and the local value stored in PX. If the local value can be mapped to a standard vocabulary, follow the guidance around the population of Raw fields (General Guidance #1).
* Evidence of medications administered in outpatient settings should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* Evidence of inpatient administrations should be present in the PROCEDURES table if that information is included with other billed/ordered PROCEDURES.
* DO NOT include records from medication administration sources (e.g., electronic medication administration records) in this table.
* If possible to determine from the source data, only include procedures that have actually occurred.
* Inclusion of laboratory orders – If possible, partners should include laboratory orders within the PROCEDURES table to support potential studies of appropriate laboratory monitoring. This includes those orders without a corresponding result in the LAB_RESULT_CM table. Do not include canceled orders.
### Columns: 
* Proceduresid
* Patid
* Encounterid
* Enc_type
* Admit_date
* Providerid
* Px_date
* Px
* Px_type
* Px_source
* Ppx
* Raw_px
* Raw_px_type
* Raw_ppx
