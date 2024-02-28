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
