This file is used to generate housing units by parcel, households and population by census blockgroups within the City's limit.

To convert the housing units to households, the following conversion factors are used.  
* `sf_occupancy_rate = 0.952 ` 
* `mf_occupancy_rate = 0.895`  
* `avg_persons_per_sfhh =  2.82` 
* `avg_persons_per_mfhh =  2.03` 

# Input Files

## parcel_filename
Its format can be found [here](https://github.com/bellevuewa/BKRCast_Tools/wiki/Create_popsim_control_file_from_hhs_growth.py#lookup_file-format)

## kc_housingUnits_file 
This file includes houseing units estimate by parcel. It can be all King County parcels, or BKR parcels. At minimum all Bellevue parcels should be included. This file is an output file from [`prepare_land_use_step_1.py `](https://github.com/bellevuewa/BKRCast_Tools/blob/master/LandUse/prepare_land_use_step_1.py). The format of this file can be found [here](https://github.com/bellevuewa/BKRCast_Tools/wiki/prepare_land_use_step_1.py#kc_du_file).


## ofm_hhs_estimate_file 
If it is for a base year, this file includes OFM estimate of number of households and people by blockgroup, and can be downloaded directly from OFM website. If it is for a future year, we can create this file by interpolating from base year and a future year PSRC synthetic population.  [`interpolate_hhs_and_persons_by_GEOID_btw_two_horizon_years.py`](https://github.com/bellevuewa/BKRCast_Tools/blob/master/SyntheticPopulation/interpolate_hhs_and_persons_by_GEOID_btw_two_horizon_years.py) will do the work for you.

Attribute   | Description  | Value
------------|--------------|--------
GEOID10     | census block group ID
OFM_hhs     | OFM estimated number of households in this blockgroup    |
OFM_persons | OFM estimated number of people in this blockgroup        |
OFM_groupquarters| OFM estimated number of people in groupquarters     | group quarters are not included in OFM_persons



# Output Files

## cob_hhs_estimate_by_blkgp_file 

Attribute   | Description  | Value
------------|--------------|--------
GEOID10     | census block group ID
SFUnits     | number of single family housing units in this blockgroup | 
MFUnits     | number of multi-family housing units in this blockgroup  | 
SF          | number of single family households in this blockgroup    |
MF          | number of multi-family households in this blockgroup     |
Total_New_hhs | total number of households in this blockgroup          |
Total_New_Persons | total number of people in this blockgroup          |
OFM_hhs     | OFM estimated number of households in this blockgroup    |
OFM_persons | OFM estimated number of people in this blockgroup        |


## cob_hhs_estimate_by_parcel_file 

Attribute   | Description  | Value
------------|--------------|--------
PSRC_ID     | PSRC parcel ID | 
SFUnits     | number of single family housing units in the parcel | 
MFUnits     | number of multi-family housing units in the parcel  |

