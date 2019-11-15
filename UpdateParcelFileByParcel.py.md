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
[Subarea_ID](https://github.com/bellevuewa/BKRCast/wiki/Subarea)| ID for each subarea | 1~14 Bellevue, 15~29 Kirkland, 30~40 Redmond, 41~50 Fringe area
[Subarea](https://github.com/bellevuewa/BKRCast/wiki/Subarea)| Subarea name | 
Factor       | Subarea adjustment factor | 

