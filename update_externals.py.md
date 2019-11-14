# Input Files
## external_file format
This is the external file used in a base year model.  Click [here](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#externalscsv) for file format.  

## landuse_file format
The first 100 columns are all placeholders (all zeros). Description of column 101 ~ 125 can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#tazdatain).  

## updated_hhs format

Column | Description | Value
-------|-------------|------
hhtaz  | BKRCast TAZ | 
total_hhs | Total hhs in a TAZ | 
total_persons | Total persons in a TAZ | 

## new_jobs_file format

Column | Description | Value
-------|-------------|------
TAZ_P  | BKRCast TAZ | 
EMPEDU_P | Edu jobs in a TAZ | 
EMPFOO_P | Food jobs in a TAZ | 
EMPGOV_P | Government jobs in a TAZ | 
EMPIND_P | Industrial jobs in a TAZ | 
EMPMED_P | Medical jobs in a TAZ | 
EMPOFC_P | Office jobs in a TAZ | 
EMPOTH_P | Other jobs in a TAZ | 
EMPRET_P | Retail jobs in a TAZ | 
EMPSVC_P | Service jobs in a TAZ | 
EMPTOT_P | Total jobs in a TAZ | 
HH_P     | Total hhs in a TAZ | 



# Output Files
## external_output_file
This is the updated externals.csv that will be used in supplemental module. Click [here](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#externalscsv) for file format.  

## updated_landuse_file
This is the updated 4K land use file tazdata.in. This file will be used in supplemental module. File format can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Auxiliary-Models#tazdatain).  
