# Tables and Columns Information

## Table: CONDITION
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| CONDITIONID             | TEXT      | 100%                    |
| PATID                   | TEXT      | 100%                    |
| ENCOUNTERID             | TEXT      | 0%                      |
| REPORT_DATE             | DATE      | 100%                    |
| RESOLVE_DATE            | DATE      | 5.04%                   |
| ONSET_DATE              | DATE      | 5.88%                   |
| CONDITION_STATUS        | TEXT      | 100%                    |
| CONDITION               | TEXT      | 100%                    |
| CONDITION_TYPE          | TEXT      | 100%                    |
| CONDITION_SOURCE        | TEXT      | 100%                    |
| RAW_CONDITION_STATUS    | TEXT      | 100%                    |
| RAW_CONDITION           | TEXT      | 100%                    |
| RAW_CONDITION_TYPE      | TEXT      | 100%                    |
| RAW_CONDITION_SOURCE    | TEXT      | 100%                    |

## Table: DEATH
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| PATID                   | TEXT      | 100%                    |
| DEATH_DATE              | DATE      | 100%                    |
| DEATH_DATE_IMPUTE       | TEXT      | 100%                    |
| DEATH_SOURCE            | TEXT      | 100%                    |
| DEATH_MATCH_CONFIDENCE  | TEXT      | 100%                    |

## Table: DEATH_CAUSE
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| PATID                   | TEXT      | 100%                    |
| DEATH_CAUSE             | TEXT      | 100%                    |
| DEATH_CAUSE_CODE        | TEXT      | 100%                    |
| DEATH_CAUSE_TYPE        | TEXT      | 100%                    |
| DEATH_CAUSE_SOURCE      | TEXT      | 100%                    |
| DEATH_CAUSE_CONFIDENCE  | TEXT      | 100%                    |

## Table: DEMOGRAPHIC
| COLUMN_NAME                     | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|---------------------------------|-----------|-------------------------|
| PATID                           | TEXT      | 100%                    |
| BIRTH_DATE                      | DATE      | 99.6%                   |
| BIRTH_TIME                      | TIME      | 99.6%                   |
| SEX                             | TEXT      | 99.26%                  |
| SEXUAL_ORIENTATION              | TEXT      | 0%                      |
| GENDER_IDENTITY                 | TEXT      | 0%                      |
| HISPANIC                        | TEXT      | 51.38%                  |
| RACE                            | TEXT      | 68.45%                  |
| BIOBANK_FLAG                    | TEXT      | 0%                      |
| PAT_PREF_LANGUAGE_SPOKEN        | TEXT      | 47.56%                  |
| RAW_SEX                         | TEXT      | 99.6%                   |
| RAW_SEXUAL_ORIENTATION          | TEXT      | 0%                      |
| RAW_GENDER_IDENTITY             | TEXT      | 0%                      |
| RAW_HISPANIC                    | TEXT      | 51.38%                  |
| RAW_RACE                        | TEXT      | 68.45%                  |
| RAW_PAT_PREF_LANGUAGE_SPOKEN    | TEXT      | 48.4%                   |

## Table: DIAGNOSIS
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| DIAGNOSISID             | TEXT      | 100%                    |
| PATID                   | TEXT      | 100%                    |
| ENCOUNTERID             | TEXT      | 100%                    |
| ENC_TYPE                | TEXT      | 100%                    |
| ADMIT_DATE              | DATE      | 100%                    |
| PROVIDERID              | TEXT      | 96.35%                  |
| DX                      | TEXT      | 100%                    |
| DX_TYPE                 | TEXT      | 100%                    |
| DX_SOURCE               | TEXT      | 100%                    |
| DX_ORIGIN               | TEXT      | 100%                    |
| PDX                     | TEXT      | 100%                    |
| DX_POA                  | TEXT      | 100%                    |
| RAW_DX                  | TEXT      | 100%                    |
| RAW_DX_TYPE             | TEXT      | 100%                    |
| RAW_DX_SOURCE           | TEXT      | 100%                    |
| RAW_PDX                 | TEXT      | 100%                    |
| RAW_DX_POA              | TEXT      | 1.42%                   |
| DX_DATE                 | DATE      | 97.88%                  |

## Table: DISPENSING
| COLUMN_NAME                     | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|---------------------------------|-----------|-------------------------|
| DISPENSINGID                    | TEXT      | 100%                    |
| PATID                           | TEXT      | 100%                    |
| PRESCRIBINGID                   | TEXT      | 0%                      |
| DISPENSE_DATE                   | DATE      | 100%                    |
| NDC                             | TEXT      | 100%                    |
| DISPENSE_SOURCE                 | TEXT      | 100%                    |
| DISPENSE_SUP                    | NUMBER    | 100%                    |
| DISPENSE_AMT                    | NUMBER    | 100%                    |
| DISPENSE_DOSE_DISP              | NUMBER    | 84.72%                  |
| DISPENSE_DOSE_DISP_UNIT         | TEXT      | 100%                    |
| DISPENSE_ROUTE                  | TEXT      | 98.2%                   |
| RAW_NDC                         | TEXT      | 100%                    |
| RAW_DISPENSE_DOSE_DISP          | TEXT      | 99.7%                   |
| RAW_DISPENSE_DOSE_DISP_UNIT     | TEXT      | 99.71%                  |
| RAW_DISPENSE_ROUTE              | TEXT      | 99.35%                  |

## Table: ENCOUNTER
| COLUMN_NAME                     | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|---------------------------------|-----------|-------------------------|
| PATID                           | TEXT      | 100%                    |
| ENCOUNTERID                     | TEXT      | 100%                    |
| ADMIT_DATE                      | DATE      | 100%                    |
| ADMIT_TIME                      | TIME      | 100%                    |
| DISCHARGE_DATE                  | DATE      | 96.71%                  |
| DISCHARGE_TIME                  | TIME      | 96.53%                  |
| PROVIDERID                      | TEXT      | 100%                    |
| FACILITY_LOCATION               | TEXT      | 100%                    |
| ENC_TYPE                        | TEXT      | 100%                    |
| FACILITYID                      | TEXT      | 100%                    |
| DISCHARGE_DISPOSITION           | TEXT      | 100%                    |
| DISCHARGE_STATUS                | TEXT      | 92.2%                   |
| DRG                             | TEXT      | 7.46%                   |
| DRG_TYPE                        | TEXT      | 100%                    |
| ADMITTING_SOURCE                | TEXT      | 99.84%                  |
| PAYER_TYPE_PRIMARY              | TEXT      | 99.99%                  |
| PAYER_TYPE_SECONDARY            | TEXT      | 95.15%                  |
| FACILITY_TYPE                   | TEXT      | 92.05%                  |
| RAW_SITEID                      | TEXT      | 0%                      |
| RAW_ENC_TYPE                    | TEXT      | 99.92%                  |
| RAW_DISCHARGE_DISPOSITION       | TEXT      | 92.25%                  |
| RAW_DISCHARGE_STATUS            | TEXT      | 92.25%                  |
| RAW_DRG_TYPE                    | TEXT      | 0%                      |
| RAW_ADMITTING_SOURCE            | TEXT      | 99.84%                  |
| RAW_FACILITY_TYPE               | TEXT      | 0%                      |
| RAW_PAYER_TYPE_PRIMARY          | TEXT      | 100%                    |
| RAW_PAYER_NAME_PRIMARY          | TEXT      | 100%                    |
| RAW_PAYER_ID_PRIMARY            | TEXT      | 100%                    |
| RAW_PAYER_TYPE_SECONDARY        | TEXT      | 95.16%                  |
| RAW_PAYER_NAME_SECONDARY        | TEXT      | 95.16%                  |
| RAW_PAYER_ID_SECONDARY          | TEXT      | 95.16%                  |

## Table: ENROLLMENT
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| PATID                   | TEXT      | 100%                    |
| ENR_START_DATE          | DATE      | 100%                    |
| ENR_END_DATE            | DATE      | 100%                    |
| CHART                   | TEXT      | 100%                    |
| ENR_BASIS               | TEXT      | 100%                    |
| RAW_CHART               | TEXT      | 100%                    |
| RAW_BASIS               | TEXT      | 100%                    |

## Table: HARVEST
| COLUMN_NAME             | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------------------|-----------|-------------------------|
| NETWORKID               | TEXT      | 100%                    |
| NETWORK_NAME            | TEXT      | 100%                    |
| DATAMARTID              | TEXT      | 100%                    |
| DATAMART_NAME           | TEXT      | 100%                    |
| DATAMART_PLATFORM        | TEXT      | 100%                    |
| CDM_VERSION             | TEXT      | 100%                    |
| DATAMART_CLAIMS         | TEXT      | 100%                    |
| DATAMART_EHR            | TEXT      | 100%                    |
| TOKEN_ENCRYPTION_KEY    | TEXT      | 100%                    |
| BIRTH_DATE_MGMT         | TEXT      | 100%                    |

## Table: HASH_TOKEN
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| PATID       | TEXT      | 100%                    |
| TOKEN       | TEXT      | 100%                    |
| TOKEN_TYPE  | TEXT      | 100%                    |
| SOURCE      | TEXT      | 100%                    |
| RAW_SOURCE  | TEXT      | 100%                    |

## Table: IMMUNIZATION
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| IMMUNIZATIONID | TEXT    | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 95%                     |
| ADMIN_DATE  | DATE      | 100%                    |
| IMMUNIZATION | TEXT     | 100%                    |
| IMM_TYPE    | TEXT      | 100%                    |
| IMM_STATUS  | TEXT      | 100%                    |
| IMM_ROUTE   | TEXT      | 100%                    |
| IMM_SITE    | TEXT      | 100%                    |
| DOSE        | TEXT      | 100%                    |
| DOSE_UNIT   | TEXT      | 100%                    |
| RAW_IMMUNIZATION | TEXT | 100%                    |
| RAW_IMM_TYPE | TEXT     | 100%                    |
| RAW_IMM_STATUS | TEXT   | 100%                    |
| RAW_IMM_ROUTE | TEXT    | 100%                    |
| RAW_IMM_SITE | TEXT     | 100%                    |
| RAW_DOSE    | TEXT      | 100%                    |
| RAW_DOSE_UNIT | TEXT    | 100%                    |

## Table: LAB_HISTORY
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| LAB_HISTORYID | TEXT    | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| LAB_DATE    | DATE      | 100%                    |
| LAB_TYPE    | TEXT      | 100%                    |
| RESULT      | TEXT      | 100%                    |
| RESULT_DATE | DATE      | 100%                    |
| LAB_LOINC   | TEXT      | 100%                    |
| LAB_NAME    | TEXT      | 100%                    |
| RAW_LAB_TYPE | TEXT     | 100%                    |
| RAW_RESULT  | TEXT      | 100%                    |
| RAW_LAB_LOINC | TEXT    | 100%                    |
| RAW_LAB_NAME | TEXT     | 100%                    |

## Table: LAB_RESULT_CM
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| LAB_RESULT_CMID | TEXT  | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| SPECIMEN_DATE | DATE    | 100%                    |
| RESULT_DATE | DATE      | 100%                    |
| LAB_LOINC   | TEXT      | 95%                     |
| LAB_RESULT  | TEXT      | 100%                    |
| RESULT_UNIT | TEXT      | 100%                    |
| LAB_PX      | TEXT      | 100%                    |
| RAW_LAB_NAME | TEXT     | 100%                    |
| RAW_LAB_LOINC | TEXT    | 95%                     |
| RAW_LAB_RESULT | TEXT   | 100%                    |
| RAW_RESULT_UNIT | TEXT  | 100%                    |
| RAW_LAB_PX  | TEXT      | 100%                    |

## Table: LDS_ADDRESS_HISTORY
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| ADDRESSID   | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ADDRESS_TYPE | TEXT     | 100%                    |
| ADDRESS_1   | TEXT      | 100%                    |
| ADDRESS_2   | TEXT      | 50%                     |
| CITY        | TEXT      | 100%                    |
| STATE       | TEXT      | 100%                    |
| ZIP         | TEXT      | 100%                    |
| COUNTY      | TEXT      | 100%                    |
| COUNTRY     | TEXT      | 100%                    |
| ADDRESS_PERIOD_START | DATE | 100%                |
| ADDRESS_PERIOD_END | DATE | 100%                  |
| RAW_ADDRESS_TYPE | TEXT | 100%                    |
| RAW_ADDRESS_1 | TEXT   | 100%                    |
| RAW_ADDRESS_2 | TEXT   | 50%                     |
| RAW_CITY    | TEXT      | 100%                    |
| RAW_STATE   | TEXT      | 100%                    |
| RAW_ZIP     | TEXT      | 100%                    |
| RAW_COUNTY  | TEXT      | 100%                    |
| RAW_COUNTRY | TEXT     | 100%                    |

## Table: MED_ADMIN
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| MEDADMINID  | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| ADMIN_DATE  | DATE      | 100%                    |
| MEDICATION  | TEXT      | 100%                    |
| DOSE        | NUMBER    | 100%                    |
| DOSE_UNIT   | TEXT      | 100%                    |
| ROUTE       | TEXT      | 100%                    |
| FREQUENCY   | TEXT      | 100%                    |
| DURATION    | NUMBER    | 100%                    |
| DURATION_UNIT | TEXT    | 100%                    |
| RXNORM      | TEXT      | 100%                    |
| RAW_MEDICATION | TEXT   | 100%                    |
| RAW_DOSE    | TEXT      | 100%                    |
| RAW_DOSE_UNIT | TEXT    | 100%                    |
| RAW_ROUTE   | TEXT      | 100%                    |
| RAW_FREQUENCY | TEXT    | 100%                    |
| RAW_DURATION | TEXT     | 100%                    |
| RAW_DURATION_UNIT | TEXT | 100%                   |
| RAW_RXNORM  | TEXT      | 100%                    |

## Table: OBS_CLIN
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| OBSCLINID   | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| OBS_DATE    | DATE      | 100%                    |
| OBS_CLIN    | TEXT      | 100%                    |
| OBS_CLIN_TYPE | TEXT    | 100%                    |
| OBS_CLIN_RESULT | TEXT  | 100%                    |
| RESULT_UNIT | TEXT      | 100%                    |
| RAW_OBS_CLIN | TEXT     | 100%                    |
| RAW_OBS_CLIN_TYPE | TEXT | 100%                   |
| RAW_OBS_CLIN_RESULT | TEXT | 100%                 |
| RAW_RESULT_UNIT | TEXT  | 100%                    |

## Table: OBS_GEN
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| OBSGENID    | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| OBS_DATE    | DATE      | 100%                    |
| OBS_GEN     | TEXT      | 100%                    |
| OBS_GEN_TYPE | TEXT     | 100%                    |
| OBS_GEN_RESULT | TEXT   | 100%                    |
| RESULT_UNIT | TEXT      | 100%                    |
| RAW_OBS_GEN | TEXT      | 100%                    |
| RAW_OBS_GEN_TYPE | TEXT | 100%                    |
| RAW_OBS_GEN_RESULT | TEXT | 100%                  |
| RAW_RESULT_UNIT | TEXT  | 100%                    |

## Table: PCORNET_TRIAL
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| TRIALID     | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| PARTICIPANTID | TEXT    | 100%                    |
| SITEID      | TEXT      | 100%                    |
| ENROLLMENT_STATUS | TEXT | 100%                   |
| ENROLLMENT_DATE | DATE  | 100%                    |
| CONSENT_DATE | DATE    | 100%                    |
| WITHDRAWAL_DATE | DATE | 100%                    |
| WITHDRAWAL_REASON | TEXT | 100%                  |
| TRIAL_OUTCOME | TEXT   | 100%                    |
| RAW_ENROLLMENT_STATUS | TEXT | 100%              |
| RAW_WITHDRAWAL_REASON | TEXT | 100%              |
| RAW_TRIAL_OUTCOME | TEXT | 100%                  |

## Table: PROCEDURES
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| PROCEDURESID| TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| PROC_DATE   | DATE      | 100%                    |
| PROCEDURE   | TEXT      | 100%                    |
| PROC_TYPE   | TEXT      | 100%                    |
| MODIFIER    | TEXT      | 100%                    |
| PX          | TEXT      | 100%                    |
| PX_TYPE     | TEXT      | 100%                    |
| ANATOMIC_SITE | TEXT    | 100%                    |
| LATERALITY  | TEXT      | 100%                    |
| PROC_PRF    | TEXT      | 100%                    |
| OBSERVATION | TEXT      | 100%                    |
| RAW_PROCEDURE | TEXT   | 100%                    |
| RAW_PROC_TYPE | TEXT   | 100%                    |
| RAW_MODIFIER | TEXT    | 100%                    |
| RAW_PX       | TEXT    | 100%                    |
| RAW_PX_TYPE  | TEXT    | 100%                    |
| RAW_ANATOMIC_SITE | TEXT | 100%                  |
| RAW_LATERALITY | TEXT  | 100%                    |
| RAW_PROC_PRF | TEXT    | 100%                    |
| RAW_OBSERVATION | TEXT | 100%                    |

## Table: PROVIDER
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| PROVIDERID  | TEXT      | 100%                    |
| PROVIDER_NAME | TEXT    | 100%                    |
| SPECIALTY   | TEXT      | 100%                    |
| NPI         | TEXT      | 100%                    |
| PROVIDER_TYPE | TEXT    | 100%                    |
| AFFILIATION | TEXT      | 100%                    |
| PROVIDER_START_DATE | DATE | 100%                 |
| PROVIDER_END_DATE | DATE | 100%                   |
| RAW_PROVIDER_NAME | TEXT | 100%                   |
| RAW_SPECIALTY | TEXT   | 100%                    |
| RAW_NPI     | TEXT      | 100%                    |
| RAW_PROVIDER_TYPE | TEXT | 100%                   |
| RAW_AFFILIATION | TEXT  | 100%                    |

## Table: VITAL
| COLUMN_NAME | DATA_TYPE | COMPLETENESS_PERCENTAGE |
|-------------|-----------|-------------------------|
| VITALID     | TEXT      | 100%                    |
| PATID       | TEXT      | 100%                    |
| ENCOUNTERID | TEXT      | 100%                    |
| MEASURE_DATE| DATE      | 100%                    |
| VITAL_STATUS| TEXT      | 100%                    |
| HEIGHT      | NUMBER    | 100%                    |
| WEIGHT      | NUMBER    | 100%                    |
| BMI         | NUMBER    | 100%                    |
| BP_SYSTOLIC | NUMBER    | 100%                    |
| BP_DIASTOLIC| NUMBER    | 100%                    |
| HEART_RATE  | NUMBER    | 100%                    |
| RESPIRATORY_RATE | NUMBER | 100%                  |
| TEMPERATURE | NUMBER    | 100%                    |
| O2_SAT      | NUMBER    | 100%                    |
| RAW_HEIGHT  | TEXT      | 100%                    |
| RAW_WEIGHT  | TEXT      | 100%                    |
| RAW_BMI     | TEXT      | 100%                    |
| RAW_BP_SYSTOLIC | TEXT  | 100%                    |
| RAW_BP_DIASTOLIC | TEXT | 100%                    |
| RAW_HEART_RATE | TEXT  | 100%                    |
| RAW_RESPIRATORY_RATE | TEXT | 100%                |
| RAW_TEMPERATURE | TEXT | 100%                    |
| RAW_O2_SAT  | TEXT      | 100%                    |
