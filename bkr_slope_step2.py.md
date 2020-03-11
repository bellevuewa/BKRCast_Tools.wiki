# Input variables

Variables | Description | Sample Value
----------|-------------|------
`geodb`   |file geodatabase path | `V:\TransDeptGIS\GeoDB\Planning\Modeling\BKRCast_BikeNetwork.gdb`
`in_fc`   |elevation raster file path| `V:\ExternalData\UWGeology\GeoMapNWFeb2010\usgs_dem_30ft`
`output_dir` | output directory for final results
[ij_df.csv](directional-links) | directional links, output from bike_slope.py
[ji_df.csv](directional-links) | directional links, output from bike_slope.py 
in_point_features | points with all associated link attributes | link_components_full

# Outputs

File Name    | Description | 
-------------|-------------|
[emme_attr.in](https://github.com/bellevuewa/BKRCast/wiki/File-Formats#emme_attrin) | an EMME transaction file that is used as an input file to the bike model
emme_attr.csv| same file as emme_attr.in but is friendly with ArcMap.
out_point_features | point with elevation

