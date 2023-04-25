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

