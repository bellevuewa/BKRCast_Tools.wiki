# Input Files
## Original_ESD_Parcel_File_Name
This is also called parcels urbansim file. The file format can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).  

## Conversion_Factors_File_Name
This file provides sqft_to_job conversion rate and occupancy rate.  

Column | Description  | Value
-------|--------------|-------
[Employment]_[Density] | Conversion rate by employment and density. | Employment = [Edu, Foo, Gov, Ind, Med, Ofc, Oth, Ret, Svc] Density = [VeryLow, Low, Med, High, VeryHigh] 
NoEmp | | 

Row   | Description | Value
------|-------------|---------
Sqft_to_Job_Rate | Conversion rate | 
Occupied_Rate    | Occupancy rate  | 0 .. 1

## Subarea_Adjustment_Factor_File_Name
This file provides subarea adjustment factors for conversion rate. 

Column | Description  | Value
-------|--------------|-------
Jurisdiction | Local cities | Bellevue, Kirkland, Redmond, Fringe area
[Subarea_ID](https://github.com/bellevuewa/BKRCast/wiki/Subarea)| ID for each subarea | 1-14 Bellevue, 15-29 Kirkland, 30-40 Redmond, 41-50 Fringe area
[Subarea](https://github.com/bellevuewa/BKRCast/wiki/Subarea)| Subarea name | 
Factor       | Subarea adjustment factor | 

## Parcels_Sqft_File_Name
This is the updated King County parcel file. The file format can be found [here](https://github.com/bellevuewa/BKRCast_Tools/wiki/replace_kingcounty_sqft_with_local_estimate.py#original_parcel_file_name)  

## TAZ_Subarea_File_Name
This provides BKRCast TAZ to subarea mapping table.  

Column | Description  | Value
-------|--------------|-------
Jurisdiction | Local cities | BELLEVUE, BellevueFringe, KIRKLAND, KirklandFringe, REDMOND, RedmondFringe, Rest of KC, External
TAZNUM | BKRCast TAZ | 
LUType | Land use type | Regular, Park, External, Elementary School, Middle School, High School, College
[Subarea](https://github.com/bellevuewa/BKRCast/wiki/Subarea) | Subarea ID | 1-14 Bellevue, 15-29 Kirkland, 30-40 Redmond, 41-50 Fringe area
[SubareaName](https://github.com/bellevuewa/BKRCast/wiki/Subarea) | Subarea name | 

## TAZ_adjustment_file_name
This file provides conversion rate adjustment factors at TAZ level. So far only Bellevue Square (#11) has an adjustment factor.  

Column | Description  | Value
-------|--------------|-------
BKRCastTAZ | BKRCast TAZ | 1..1530
TAZFactor  | Adjustment factor | 

## Hh_and_person_file
This is the synthetic population h5 file. The file format can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5).  

# Output Files
## Output_Parcel_File_Name
This is also called parcels urbansim file. The file format can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#primary-parcel-file-parcels_urbansimtxt).  



