# Data Sources: 

Data Source | Description| Access allowed to:
-- | -- | --
MUHC Cerner Millennium | MUHC Electronic Health Record System | MU - Columbia & UMKC
MUHC GEIDx | MUHC Billing Records | MU - Columbia & UMKC
Ellis Fischel Cancer Registry | Ellis Fischel Cancer Center’s cancer registry with outcomes data for cancer patients | MU - Columbia & UMKC
Social Security Death Master File | The Death Master File (DMF) from the Social Security Administration (SSA) is a data source that is created from internal SSA records of deceased persons possessing social security numbers and whose deaths were reported to the SSA. | MU - Columbia & UMKC
MUHC Cerner CoPathPlus | MUHC Anatomical Pathology Data | MU - Columbia & UMKC
MUHC Outpatient Pharmacy Dispensing System | MUHC Outpatient Pharmacy Data | MU - Columbia & UMKC

# Date Shifting 

We will preserve the relationship between care encounters but randomly shifted dates. The presented date may be up to 365 days before the actual date of service. The dates are shifted backwards up to 365 days in increments of seven (one week). A patient has the same shift value across all dates to maintain temporal relationship within the patient’s record. The algorithm shifts date for the same individual the same number of days; thus, preserving relationship between care encounters supporting studies requiring longitudinal aspect of clinical observations. 

# Harvest Table 


# Existing Ontology
## Demographics
* Age
* Data Completeness 
* Hispanic 
* Race
* Sex
* Vital Status 

## Visit Details
* Age at visit
* Length of stay
* Visit type

## Social Determinants of Health 
* Primary insurance 
* Tobacco smoking status

## Vital Signs
* Body height
* Body mass index
* Body Temperature
* Body weight measured
* Breaths
* Heart Rate
* Intravascular diastolic
* Intravascular mean
* Intravascular systolic
* Oxygen saturation 

## Diagnosis
Most/ all 
ICD-10-CM
ICD-9-CM
Combined ICD-10 and ICD-9

## Procedures 
Most/ all 
* CPT-4
* ICD-10-PCS
* ICD-9-PCS
* HCPCS 

## Medications
Most/ all RxNorm meds sorted by 
* Alphabetics 
* VA Classes

## Laboratory Tests 
* Chemistry 
* Drug Doses
* Drug/TOX
* Hematology/Coagulation
* Microbiology
* Urinalysis 

## Clinical Observations
At this moment we have clinical observations that takes numerical result values. We are actively enhancing the observations. 

## COVID-19 
* Course of illness
* Diagnosis (CDC Case Definition)
* Diagnostic Laboratory Tests
* Linkage to patient demographic table 



