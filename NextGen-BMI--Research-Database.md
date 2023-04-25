# Data Sources

MUHC Cerner Millennium | MUHC Electronic Health Record System | MU - Columbia & UMKC
-- | -- | --
MUHC GEIDx | MUHC Billing Records | MU - Columbia & UMKC
Ellis Fischel Cancer Registry | Ellis Fischel Cancer Center’s cancer registry with outcomes data for cancer patients | MU - Columbia & UMKC
American Community of Survey | Social, Economic, Housing and Demographic characteristics represented with geographical boundaries. The dataset is available publicly. | MU - Columbia & UMKC
Social Security Death Master File | The Death Master File (DMF) from the Social Security Administration (SSA) is a data source that is created from internal SSA records of deceased persons possessing social security numbers and whose deaths were reported to the SSA. | MU - Columbia & UMKC
Socioeconomic Indicator Indexes | An index representing a region’s socioeconomic conditions (e.g., Area Deprivation Index (ADI)). | MU - Columbia & UMKC
MUHC Cerner CoPathPlus | MUHC Anatomical Pathology Data | MU - Columbia & UMKC
Foundation Medicine | MUHC Genomic Testing Data | MU - Columbia & UMKC
MUHC Outpatient Pharmacy Dispensing System | MUHC Outpatient Pharmacy Data | MU - Columbia & UMKC



# Date Shifting 

We will preserve the relationship between care encounters but randomly shifted dates. The presented date may be up to 365 days before the actual date of service. The dates are shifted backwards up to 365 days in increments of seven (one week). A patient has the same shift value across all dates to maintain temporal relationship within the patient’s record. The algorithm shifts date for the same individual the same number of days; thus, preserving relationship between care encounters supporting studies requiring longitudinal aspect of clinical observations. 

# Harvest Table 
