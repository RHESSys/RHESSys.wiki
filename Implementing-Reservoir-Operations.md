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
