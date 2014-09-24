# In Stream Routing
**Purpose:** The streamtable is only necessary if stream routing is going to be incorporated into the model.

**Approach:** The streamtable describes connectivity between reaches within the stream. A GRASS interface program (_cst_) generates the streamtable from the set of images that describe the stream, DEM and landscape partitioning. The _cst_ program describes each reach's cross section, upstream and downstream reaches and lateral patches, which are used to model stream routing. The _cst_ program uses GRASS raster images to create the streamtable.


**To create the streamable:**
Start GRASS.
At the GRASS prompt, type the command:

grass> cst output=<output_filename> stream=<stream_raster> dem=<dem_raster> patch=<patch_raster> zone=<zone_raster> hill=<hillslope_raster> [basin=<>][ManningsN=<>][streamTopWidth=<>][streamBottomWith=<>][streamDepth=<>][maxPasses=<>]

Fill in the name of the appropriate raster map within the brackets. The resultant streamtable output file (output_filename) will be written to your working directory. By convention, streamtables should start with the prefix stream, appended with a name to identify it's purpose, such as the name of the study area, ie. stream.w8. Move the streamtable to the flowtables directory.

**Streamtable structure:** The first line will consist of one number, which lists the number of reaches in the stream representation. The streamtable format lists the reach ID, bottom width, top width, max height, slope, Manning, length, Numbers of adjacent patches, patch, zone, and hill ID's for the adjacent patches which the lateral flow comes from, number of upstream reaches, reach ID of upstream reaches, number of downstream reaches and reach ID of downstream reaches.

**RHESSys command line format:** add the -str command line option to the RHESSys command line to invoke stream routing.

add the -stro command line option to the RHESSys command line for stream routing output. If the -stro option is used without a stream reach ID, then all reaches will be output. For output on a particular reach, include the reach ID, i.e.: -stro ###

**New Output Variable:** In the basin daily output file, new variable: routedstreamflow.

If the -str option was included on the command line, the variable routedstreamflow will contain the streamflow (mm) in the outlet of the basin after routing. If the -str option was not included, the output variable routedstreamflow will contain zero's.

If the -stro option was included on the command line, a new stream routing output file will be generated, streamrouting_daily. This file will contain the following:
day, month, year, reachID, routedstreamflow (m3/s)


# Implementing Reservoir Operations
**Purpose:** include a reservoir or dam in the model
Necessary for reservoir operation, must be used with stream routing (-str)
**RHESSys command line format:** -res filename	

(must use with –str(stream routing)

**Reservoir file format:**

	
num_reservoir -		Total number of reservoirs in the basin

reach_ID -		Reach ID of the reservoir outlet

reservoir_ID -		Reservoir ID

flag_min_flow_storage -		If minimum outflow have a high priority than minimum storage, 0;otherwise,1
 
min_storage (10000m3) -	Minimum storage of the reservoir

min_flow (m3/s) -	        Minimum outflow of the reservoir

month_max_storage (10000m3) -	Maximum storage of the reservoir varying by month



**Example**

3

1472 1 1 140 0.0 

300 300 300 300 300 300 160 160 160 300 300 300


1414 2 0 130 0.02

250 250 250 250 250 250 140 140 140 250 250 250

1400 3 1 130 0.02

250 250 250 250 250 250 140 140 140 250 250 250

