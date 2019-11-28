# Input Files
## original_seed_households_file
This file is directly downloaded from ACS website.  

## original_seed_population_file
This file is directly downloaded from ACS website.  

## puma_county_lookup_file
This is a lookup table between PUMA, County ID (FIPS) and County Name.  It is in csv format.

Column | Description 
-------|------------
PUMACE10 | PUMA in 2010 Census
FIPS | County ID, King: 33; Snohomish: 61; Kitsap: 35; Pierce: 53
County | County Name


# Output Files
## output_hhs and output_persons
These files are filtered seed housholds and persons. The format can be found [here](https://github.com/bellevuewa/BKRCast/wiki/Inputs#synthetic-population-hh_and_personsh5).

