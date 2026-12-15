Human-induced and other environmental and management timeseries inputs (Under construction)    

Dated timeseries file extensions    

fertilizer_NO3    
fertilizer_NH4    
irrigation    
snow_melt_input    
biomass_removal_percent    
pspread (probability of fire spread)        
PH (phosphorus)    
grazing_Closs (Carbon lost to grazing animals)    


input to a patch level base station - you must add the state variable patch_base_station_ID after patch_n_basestations to the patch level in the worldfile - and change the number of patch_n_basestations from 0 to 1.    

create a patch base station file (i.e. additional base station file to the climate base station file - example below) with a different base_station_ID than the one used for climate (rain, tmax/tmin) inputs.    

in this patch base station (i.e. DatedSeq_base), at the bottom of the file after the standard base station lines, you list the input prefix for the dated timeseries (just as with the climate base station file), then the number of optional inputs, then list the optional input name extension (here using irrigation - but can use any of the above extensions and associated inputs, i.e. fertilizer_N03, etc...).      


format of the timeseries (here using irrigation): the first line lists the number of inputs in the timeseries, followed by each input with the year month day hour and value, i.e.     

6605    
1990 1 1 1 3.467965e-06    
1990 1 2 1 3.467965e-06    
etc...)        

unlike climate timeseries inputs, these dated timeseries inputs do not have to have an entry for every day. only the specific date and value for an entry must be included.


and you would need to list both of the base_stations in the header, so just include the patch base station after the clim base station in the header.

if you only want the input applied in specific places of the watershed, a map must be created to determine areas where it should be applied, i.e. a spatial classification map of areas that are to get irrigated or not.    
Make a second patch base station file (i.e. copy DatedSeq_base to Dummy_base), assign a different base_station_id, and list the input prefix for the dummy input (again irrigation). The dummy irrigation dated sequence file will only need an entry of 1 followed by a date with a value of 0.    

1        
1990 1 1 1 0    

in the map, assign irrigated areas the base_station_id in the DatedSeq_base file, and give non irrigated areas the base_station_id in the Dummy_base file.     
use that map to define the patch level variable patch_base_station_ID in the worldfile, and list all three of the base station files in the header: Climate_base file, DatedSeq_base file, Dummy_base file     

(presuming the climate base station file has a base_station_ID of 101, assign the patch base station file a base_station_ID of 201)    

Example Patch Base Station File    

201                     base_station_id    
100.0                   x_coordinate    
100.0                   y_coordinate    
557.0                   z_coordinate    
3.5                     effective_lai    
10.0                    screen_height    
NULL                    annual_climate_prefix    
NULL                    monthly_climate_prefix    
NULL                    daily_climate_prefix    
NULL                    hourly_climate_prefix    
../clim/DatedSeq    dated_climate_prefix    
1                       number_dated_sequences    
irrigation    

This base station will read in the file DatedSeq.irrigation that will contain:    

6605    
1990 1 1 1 3.467965e-06    
1990 1 2 1 3.467965e-06    
etc...)      

If using a map and need the second dummy base station file (give it an ID of 301):    

301                     base_station_id    
100.0                   x_coordinate    
100.0                   y_coordinate    
557.0                   z_coordinate    
3.5                     effective_lai    
10.0                    screen_height    
NULL                    annual_climate_prefix    
NULL                    monthly_climate_prefix    
NULL                    daily_climate_prefix    
NULL                    hourly_climate_prefix    
../clim/Dummy    dated_climate_prefix    
1                       number_dated_sequences    
irrigation    

This base station will read in the file Dummy.irrigation that will contain:    

1    
1990 1 1 1 0    
      

