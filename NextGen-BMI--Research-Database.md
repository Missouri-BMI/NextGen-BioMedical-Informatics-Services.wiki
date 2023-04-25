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

# Data Types 

* Aggregated Data Set: The aggregated dataset consists of summary statistics and does not contain row level patient data. Such dataset is considered de-identified information. 
* De-Identified Data Set: De-identified Data Set is created in accordance with the requirements for de-identification of Protected Health Information under 45 CFR §164.514(b). 
* Limited Data Set: Limited Data Set is created based on 45 CFR §164.514(e). 
* Identified Data Set: Data Set that contains information that is specific to individual patients and is not De-identified Information. Depending on the source, Identifiable Data may or may not be PHI, as defined in HIPAA. 


# Inclusion of HIPAA Defined Identifiers in Different Types of Data 

HIPAA defined Identifier | Included in identified dataset | Included in limited dataset | Included in de-identified dataset | Included in aggregated dataset
-- | -- | -- | -- | --
Name | Yes | No | No | No
Geographic information smaller than state | Yes | Town, city, state, and zip code are included | Only state is included | No
Elements of dates including birth date, admission date, date of death, and all ages >89 years of age | Yes | Yes | Actual dates are not included. Only shifted dates are included. See date shift algorithm. | No
Telephone numbers | Yes | No | No | No
Fax numbers | Yes | No | No | No
Electronic mail addresses | Yes | No | No | No
Social security numbers | Yes | No | No | No
Medical record numbers | Yes | No | No | No
Health plan beneficiary numbers | Yes | No | No | No
Account numbers | Yes | No | No | No
Certificate/license numbers | Yes | No | No | No
Vehicle identifiers & serial numbers, including license plate numbers | Yes | No | No | No
Device identifiers & serial numbers | Yes | No | No | No
Web Universal Resource Locators (URLs) | Yes | No | No | No
Internet Protocol (IP) address numbers | Yes | No | No | No
Biometric identifiers, including fingers and voice prints | Yes | No | No | No
Full face photographic images & any comparable images | Yes | No | No | No
Any other unique identifying number, characteristic, or code | Yes | No | No | No



# Date Shifting 

We will preserve the relationship between care encounters but randomly shifted dates. The presented date may be up to 365 days before the actual date of service. The dates are shifted backwards up to 365 days in increments of seven (one week). A patient has the same shift value across all dates to maintain temporal relationship within the patient’s record. The algorithm shifts date for the same individual the same number of days; thus, preserving relationship between care encounters supporting studies requiring longitudinal aspect of clinical observations. 

# Harvest Table 
