This file reads land use input file from Community Development and generates number of jobs, sqft, and housing units by parcel for a defined subarea.  

# Input Files
## kingcsqft
Parcel-based land use estimate. For base year, it covers king county area; For other horizon years, it covers the City of Bellevue only. Jobs are converted from SQFT based on conversion rate and job density. 

Attribute | Description  | Value
----------|--------------|---------
PSRC_ID   | parcel ID (by PSRC) | 
JURIS     | jurisdiction | 
BKRCASTTAZ| BKRCast TAZ  |
MMA_NAME  | MMA name (only for BKR area) |
SQFT_EDU  | edu square foot |
SQFT_FOOD | food square foot |
SQFT_GOV  | gov square foot |
SQFT_IND  | industrial square foot |
SQFT_MED  | medical square foot |
SQFT_OFF  | office square foot |
SQFT_RET  | retail square foot |
SQFT_RSV  | rsv square foot  | not used, always 0
SQFT_SERV | service square foot |
SQFT_OTH  | other square foot |
SQFT_NONE | none square foot, not used | 
SQFT_TOTAL| total square foot |
UNITS_SF  | single family housing units |
UNITS_MF  | multi-family housing units |
JOBS_EDU  | edu jobs | 
JOBS_FOOD | food jobs|
JOBS_GOV  | gov jobs | 
JOBS_IND  | industrial jobs | 
JOBS_MED  | medical jobs | 
JOBS_OFF  | office jobs |
JOBS_RET  | retail jobs | 
JOBS_RSV  | rsv jobs | not used, always 0
JOBS_SERV | service jobs | 
JOBS_OTH  | other jobs | 
JOBS_TOTOAL | total jobs |

## lookup_file
Look up table between PSRC_ID, BKRCast TAZ, MMA, Jurisdiction and other attributes. The file format can be found [here](https://github.com/bellevuewa/BKRCast_Tools/wiki/Create_popsim_control_file_from_hhs_growth.py#lookup_file-format).  

## subarea_file
Look up table between BKRCast TAZ, MMA, jurisdiction and other attributes. The file format can be found [here](https://github.com/bellevuewa/BKRCast_Tools/wiki/UpdateParcelFileByParcel.py#taz_subarea_file_name).

# Output Files
Three output files will be generated for a predefined subarea. The subarea can be a combination of `BELLEVUE`, `KIRKLAND`, `REDMOND`,`BellevueFringe`, `KirklandFringe`, and `RedmondFringe`. If you want to cover all area defined in `kingcsqft`, set the `subset_area` to an empty list.

## kc_job_file
Parcel based job file for defined subarea.  

Attribute | Description  | Value
----------|--------------|---------
PSRC_ID   | parcel ID (by PSRC) | 
EMPEDU_P  | edu jobs | 
EMPFOO_P  | food jobs |
EMPGOV_P  | gov jobs |
EMPIND_P  | industrial jobs |
EMPMED_P  | medical jobs |
EMPOFC_P  | office jobs |
EMPRET_P  | retail jobs |
EMPRSC_P  | RSC jobs, not used | always 0
EMPSVC_P  | service jobs | 
EMPOTH_P  | other jobs | 
EMPTOT_P  | total jobs |
Jurisdiction | jurisdiction name | 
BKRCast   | BKRCast TAZ number |
Subarea   | MMA ID, only for BKR area | 0 for outside of BKR area
SubareaName | MMA name | blank for outside of BKR area

## kc_SQFT_file
Parcel based square foot file. 

Attribute | Description  | Value
----------|--------------|---------
PSRC_ID   | parcel ID (by PSRC) | 
SQFT_EDU  | edu square foot |
SQFT_FOO | food square foot |
SQFT_GOV  | gov square foot |
SQFT_IND  | industrial square foot |
SQFT_MED  | medical square foot |
SQFT_OFC  | office square foot |
SQFT_RET  | retail square foot |
SQFT_RSV  | rsv square foot  | not used, always 0
SQFT_SVC | service square foot |
SQFT_OTH  | other square foot |
SQFT_TOTAL| total square foot |
Jurisdiction | jurisdiction name | 
BKRCast   | BKRCast TAZ number |
Subarea   | MMA ID, only for BKR area | 0 for outside of BKR area
SubareaName | MMA name | blank for outside of BKR area


## kc_du_file
Parcel based housing units file.  
 
Attribute | Description  | Value
----------|--------------|---------
PSRC_ID   | parcel ID (by PSRC) | 
SFUnits   | single family housing units |
MFUnits   | multi-family housing units |
Jurisdiction | jurisdiction name | 
BKRCast   | BKRCast TAZ number |
Subarea   | MMA ID, only for BKR area | 0 for outside of BKR area
SubareaName | MMA name | blank for outside of BKR area



## error_parcel_file