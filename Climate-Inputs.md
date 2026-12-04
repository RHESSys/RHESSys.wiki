<a name="top"></a>

## Implementing different types of climate data

1. [Standard Climate Input](#met-station-based-climate-data)   
    [Climate Input Extensions](#climate-input-extensions)  
    [Read already formatted RHESSys climate files into R](#read-already-formatted-rhessys-climate-files-into-r)
2. [Gridded Climate Input](#ascii-gridded-climate-data)
3. [NetCDF](#netcdf)


## Met Station Based Climate Data

Observations from a meteorologic station (i.e. Point Data - observations come from a single location)    
Climate data in this format is based on having a single rule file (called a _base_station_) for each meteorological station being used.  Each met station is represented by a unique _base_station_ file, which references a **set** of climate data inputs. At minimum, a set of climate inputs include precipitation, maximum temperature, & minimum temperature; there are also a number of optional inputs that can be included. (one timeseries file for each of the climate variable inputs, all sharing the same prefix to create a **set** of climate inputs). A _base_station_ file is linked to the _zone_ level of the _worldfile_ by an ID. The timeseries inputs referenced in the _base_station_ will be applied to all areas of a watershed linked to that _base_station_ file by an ID affiliated with a zone (assigned as the _base_station_ID_ in the _base_station_ file and referenced by the _zone_basestation_ID_ in the _worldfile_). A single met station (_base_station_) will typically serve multiple (or all) zones within the landscape. Each distinct **set** of climate station data is described by a unique _base_station_ file. At minimum, daily time series for X.tmin, X.tmax, and X.rain are required.    
Typically, a _base_station_ file and associated timeseries files are named for the met station, i.e.:    
for met data obtained from a climate station named cs2met, the _base_station_ would be named cs2met_base, and the timeseries files would be named cs2met_daily.rain, cs2met_daily.tmin, cs2met_daily.tmax.       


**Example Base Station File: with the minimum required input files referenced**

|Input|Description|Explanatory Information|
|---------|---------|---------------------|    
101| base_station_id| _use same ID to define zone_basestation_ID state variable in worldfile_    
100.0| x_coordinate| _not currently used_    
100.0| y_coordinate | _not currently used_   
XXX| z_coordinate (meters) | _Elevation of met station where data was collected_   
XX| effective_lai (m2/m2)|_General LAI for watershed_   
X| screen_height (meters)|_height of sensor the climate data came from_     
annual| annual_climate_prefix|_include path to & timeseries PREFIX if including annual climate data inputs_    
0 |number_non_critical_annual_sequences  |_**number** of optional inputs included_  
monthly| monthly_climate_prefix|_include path to & timeseries PREFIX if including monthly climate data inputs_    
0 |number_non_critical_monthly_sequences   |_**number** of optional inputs included_ 
**../clim/EXAMPLE** |daily_climate_prefix|_path to & name of daily timeseries **PREFIX**_    
0   |number_non_critical_daily_sequences|  _**number** of optional inputs included_
hourly| hourly_climate_prefix|_include path to & timeseries PREFIX if including hourly climate data inputs_    
0| number_non_critical_hourly_sequences|_**number** of optional inputs included_

The above base_station file references a set of daily climate timeseries inputs with the prefix EXAMPLE, and includes:    
* The required climate input files: EXAMPLE.rain, EXAMPLE.tmax, EXAMPLE.tmin    

**Example Base Station File: including optional climate inputs**

|Input|Description|Explanatory Information|
|---------|---------|---------------------|    
101| base_station_id| _use same ID to define zone_basestation_ID state variable in worldfile_    
100.0| x_coordinate| _not currently used_    
100.0| y_coordinate | _not currently used_   
XXX| z_coordinate (meters) | _Elevation of met station where data was collected_   
XX| effective_lai (m2/m2)|_General LAI for watershed_   
X| screen_height (meters)|_height of sensor the climate data came from_     
annual| annual_climate_prefix|_include path to & timeseries PREFIX if including annual climate data inputs_ 
0 |number_non_critical_annual_sequences  |_**number** of optional inputs included_  
monthly| monthly_climate_prefix|_include path to & timeseries PREFIX if including monthly climate data inputs_ 
0 |number_non_critical_monthly_sequences |_**number** of optional inputs included_   
../clim/EXAMPLE |daily_climate_prefix|_path to and name of daily timeseries prefix_    
**2**   |number_non_critical_daily_sequences|_**number** of optional inputs included_     
**daytime_rain_duration** |**extension** of optional input|_timeseries file must have same PREFIX as rain/tmax/tmin files_   
**relative_humidity**|**extension** of optional input| 
hourly| hourly_climate_prefix|_include path to & timeseries PREFIX if including hourly climate data inputs_ 
0| number_non_critical_hourly_sequences|_**number** of optional inputs included_
  

The above base_station file references a set of daily climate timeseries inputs with the prefix EXAMPLE, and includes:    
* The required climate input files: EXAMPLE.rain, EXAMPLE.tmax, EXAMPLE.tmin (designated by the PREFIX given on the _daily_climate_prefix_ line)    
* And in this example, also the optional input files: EXAMPLE.daytime_rain_duration, EXAMPLE.relative_humidity (designated by the EXTENSIONS listed under the _number_non_critical_daily_sequences_ line - RHESSys assumes these optional inputs will have the same prefix as the required files).    

A standard base_station text file looks like this:

    101                     base_station_id
    100.0                   x_coordinate
    100.0                   y_coordinate
    640.0                   z_coordinate
    3.5                     effective_lai
    10.0                    screen_height
    annual                  annual_climate_prefix
    0                       number_non_critical_annual_sequences
    monthly                 monthly_climate_prefix
    0                       number_non_critical_monthly_sequences
    ../clim/cs2met          daily_climate_prefix
    0                       number_non_critical_daily_sequences    
    hourly                  hourly_climate_prefix
    0                       number_non_critical_hourly_sequences     

A base_station text file including 2 optional daily time series inputs (wind speed and relative humidity):    

    101                     base_station_id
    100.0                   x_coordinate
    100.0                   y_coordinate
    640.0                   z_coordinate
    3.5                     effective_lai
    10.0                    screen_height
    annual                  annual_climate_prefix
    0                       number_non_critical_annual_sequences
    monthly                 monthly_climate_prefix
    0                       number_non_critical_monthly_sequences
    ../clim/cs2met          daily_climate_prefix
    2                       number_non_critical_daily_sequences    
    wind    
    relative_humidity    
    hourly                  hourly_climate_prefix
    0                       number_non_critical_hourly_sequences  



A _base_station_ file can be created manually by editing an existing file (i.e. copy the text above and edit), or generated using the RHESSysIOinR package [IOin_clim](https://github.com/RHESSys/RHESSysIOinR/blob/master/R/IOin_clim.R) function.    

To generate in Rstudio (set all the variables to reflect base station of interest, i.e. z_coordinate=XXX should be the elevation of the station the observed data was collected from):    

    example_base = IOin_clim(
      base_station_id = 101,
      x_coordinate = 100.0,
      y_coordinate = 100.0,
      z_coordinate = 945,
      effective_lai = 3.5,
      screen_height = 2,
      daily_prefix = "../clim/example_daily"    

This will create an R object called example_base (referencing your daily climate inputs with the prefix example_daily).    
You can use this R object as an input to the RHESSysIOinR functions run_rhessys_single and run_rhessys_multi by setting the clim_base option = example_base.    
Or, you can export it as a text file to edit & input manually, as follows:      

    write.table(example_base, file="example_base", row.names=F, col.names=F, quote=F)    



## Climate Input Extensions    
RHESSys can take both natural timeseries inputs (i.e. precipitation, n-deposition), as well as human-induced timeseries inputs (irrigation, fertilizer application, septic system leakage). For all inputs other than the required rain/tmin/tmax inputs, use the appropriate extension (with the same PREFIX used to name the rain/tmin/tmax files).    

|Required|      |             |          |               
|File Extension | Description | Units    |
|----------------|-------------|---------|    
.rain (REQUIRED)| precipitation (rain + snow) | meters     
.tmin (REQUIRED)| minimum daily temperature | °C    
.tmax (REQUIRED)| maximum daily temperature | °C       
.tavg | average daily temperature | °C    
.tday | Mean Daytime Temperature | °C    
.tnight | Mean Night time Temperature | °C    
.tnightmax | Night time temperature at sundown (used for soil heat flux) | °C    
.surface_Tday |                  | °C    
.surface_Tnight|                 | °C    
.tsoil | Soil temperature | °C    
.snow |           | mm     
.daytime_rain_duration | duration of rainfall | hours per day    
.dayl | day length | seconds    
.ndep_NO3 | nitrogen deposition as NO3 | kg (meters2/day)    
.ndep_NH4 | nitrogen deposition as NH4 | kg (meters2/day)  
.Ldown | incoming longwave radiation | KJ (meters2/day)    
.Kdown_direct | incoming direct shortwave radiation | KJ (meters2/day)    
.Kdown_diffuse | incoming diffuse shortwave radiation | KJ (meters2/day)    
.surface_shortwave_rad |           |W m/2 daily average     
.PAR_direct | incoming direct PAR radiation | KJ (meters2/day)    
.PAR_diffuse |	incoming diffuse PAR radiation | KJ (meters2/day)    
.relative_humidity | Relative Humidity | Range (0-1)    
.relative_humidity_max | Maximum Relative Humidity | Range (0-1)    
.relative_humidity_min | Minimum Relative Humidity | Range (0-1)    
.specific_humidity |                | kg/kg daily average
.vpd | Vapour pressure deficit | Pa    
.wind | Wind speed | meters/sec    
.wind_direction |     | degrees    
.CO2 | Carbon Dioxide | parts per million/year    
.atm_trans |          | 0-1    
.lapse_rate_tmin | minimum daily temperature lapse rate with elevation | °C/m    
.lapse_rate_tmax | maximum daily temperature lapse rate with elevation | °C/m   
.lapse_rate_tavg | average daily temperature lapse rate with elevation | °C/m    
.lapse_rate_precip_default |average daily precipitation lapse rate with elevation| m⁻¹ (fractional change per meter of elevation)    
.LAI_scalar | zone and seasonal scaling of LAI; only applied to stratum of non-zero height | Unitless    
.base_station_effective_lai |     | m2/m2    
.cloud_fraction | fraction of sky covered by clouds; used in LW rad to determine atmospheric emissivity; default assumes 1 on any day with precipitation if not used     | 0 (completely clear) to 1 (100% overcast)   
.cloud_opacity | cloud density/optical thickness; captures whether thin high cirrus clouds or thick storm clouds are overhead      |0 (transparent clouds) to 1 (max attenuation of incoming sunlight)   
.Delta_T |      | °C/day    
.dewpoint |     | °C       
.tdewpoint |     | °C   





All base station filenames being used in a simulation must be listed in the [worldfile header](https://github.com/RHESSys/RHESSys/wiki/Worldfile-Header).


### **Format for Time Series Input Files**

The first line of each input timeseries file must give the start date of the time series in standard RHESSys date fashion: Year Month Day Hour. Following the start date (on the first line), timeseries values are listed sequentially -beginning date of data followed by one value for each day - so the first input value (on the second line) will represent the precipitation for the first day, followed by each consecutive day. For example: example_daily.rain will contain the following: 

1986 1 1 1    
0.0028    
0.000    
0.0157    
0.000     

### Read already formatted RHESSys climate files into R    

When you already have RHESSys formatted climate files (i.e. NAME.rain, NAME.tmax, NAME.tmin, etc....) - they can be read into R and combined into one object with the [read_clim](https://github.com/RHESSys/RHESSysIOinR/wiki/Climate) R function.    


[Back to the top](#top)

***

***

## ASCII Gridded Climate Data   
Climate data in gridded form is not tied to any particular met station, but is a grid of climate data over the watershed such as an interpolation between multiple climate stations, or downscaled data from a climate model. While it is possible to fake gridded climate data by representing each grid cell as a unique climate station, using gridded climate files is easier to work with.

Gridded climate data will have only a single base file, and a single file for each climate variable. The base file is identical to that of non-gridded climate data, except that the first line that set the base station id is replaced with a line specifying the total number of grid cells. So if you had a gridded climate dataset identical to the one specified above, but with 4 cells, your climate base file would be:

|Input|Description|    
|---------|---------|    
4| grid_cells    
100.0| x_coordinate    
100.0| y_coordinate    
22.9| z_coordinate    
2.0| effective_lai    
22.9| screen_height    
clim\rbw_prime_annual| annual_climate_prefix    
0| number_non_critical_annual_sequences    
clim\rbw_prime_monthly| monthly_climate_prefix    
0| number_non_critical_monthly_sequences    
clim\rbw |daily_climate_prefix    
2    | number of optional inputs
ndep_NO3  | extension of optional input  
ndep_NH4   |extension of optional input 
0    | number of non critical hourly sequences
clim\rbw_prime_hourly| hourly_climate_prefix    
0| number_non_critical_hourly_sequences    

******************
The climate variable files will look similar to those from the standard met station based climate input with three important differences.     
(1) The first line specifies the total number of grid cells at the top of the climate file.     
(2) The third line (date on the second line) specifies the grid cell index for each column of data. These numbers must match up with the values of the GIS map specified as the base_station_ID variable in your template file.     
(3) The fourth line is the elevation for the grid cell, which will also match the values of your zone elevations within your world file.

The following is a climate file with four grid cells with index numbers 1-4, their elevations, and four climate data values specific to their cell:

The Data:    

|Grid Cell Index | Elevation | Climate Data for each Grid Cell|    
|----------------|-----------|--------------------------------|      
1	| 100.1	| 24, 24, 21, 19	    
2	| 200.2	| 26, 25, 23, 21	    
3	 |300.3	| 27, 25, 22, 19    
4	| 400.4	| 23, 21, 22, 18    



### _What the formatted input climate files look like:_

  
    4        
    1986 1 1 1        
    1 2 3 4    
    100.1 200.2 300.3 400.4    
    24 26 27 23    
    24 25 25 21    
    21 23 22 22    
    19 21 19 18    
    …    



### Running RHESSys with ASCII Gridded Climate Data    
Edit your template file to refer to the climate base file.    
When running RHESSys, use the command line option '-asciigrid' and RHESSs will properly deal with your ASCII gridded climate data.

[Back to the top](#top)

***

## NetCDF    
Similar to the ASCII gridded climate strategy described above, RHESSys can read NetCDF files as spatially distributed climate inputs. The method to implement is also similar: (1) setup a unique ID grid based on your NetCDF grid cells and assign zone IDs, (2) use a script to setup a NetCDF base station file, (3) run RHESSys with the NetCDF grid flag.

There is a bit of setup required to use NetCDF climate inputs. In particular, you need to create a unique ID map to match zone IDs to NetCDF cells and you need to create ID, elevation, lai, and screen height ascii maps to use as inputs to the createbas_netcdf script to create a NetCDF base station file. Specific steps are described below.

You must install NetCDF libraries to use this functionality. Follow these steps:    
1) Download the latest netcdf source code from github: http://github.com/Unidata/netcdf-c/releases    
2) Extract somewhere. Go into that directory in terminal.    
3) Setup the config file: ./configure --prefix=/usr/local --disable-netcdf-4 --disable-dap    
4) Install: make check install (NOTE: if you get a permission error, try: sudo make check install)    
5) Now compile RHESSys with the NetCDF cabability with: make netcdf=T    
This will create a RHESSys executable with NetCDF cababilities. You may want to change the executable name to something like rhessys5.19.netcdf to distinguish it from the regular RHESSys executable.
 
### Steps to generate x and y maps for using netcdf climate files:    

# Revised netCDF workflow
#NETCDF
#FireEarth/Johnson Creek/setup#
#GRASS

Mingliang Liu April 6, 2016
Modified by E. Hanan and J. Choate 8/19/2018

In this example, main GRASS location is called GRASSjc
Run this script on your targeted directory where you need save the text files (auxdata).

### Unique ID map
I created a new location as "GRASSjc.netcdf" and set the projection as Latitude-Longitude

	* Create a new location, then choose "read projection and datum terms from a georeferenced data file", then selected the tiff (that I converted from a .nc file)

### Remove any existing mask
```
r.mask -r  
```

### Bring basin map into new location
	* r.proj input=basin.jc30m location=GRASSjc mapset=PERMANENT -g
			* After running above command, GRASS will return extent information (e.g. n=44:59:59.643812N s=43:59:58.690354N w=116:01:02.90711W e=114:57:53.86318W)

### Copy the extent information to the command below (from GRASS window)
```
g.region n=44:59:59.643812N s=43:59:58.690354N w=116:01:02.90711W e=114:57:53.86318W rows=11265 cols=8162 -p
```

### Set the resolution to match the original resolution from the original mapset 
	* (i.e., GRASSjc) (here it is 10 meter to 0.3 second); this is a coversion (to go from meters to seconds)
	* Need to figure out what line above means ... in the info printed to the screen, we rounded down to 0.3 (NS resolution), then run:
```
g.region res=00:00:0.3 -a -p
```

### Reproject the basin mask to ll projection
```
r.proj input=basin.jc30m location=GRASSjc mapset=PERMANENT output=basin.jc method=nearest --verbose --overwrite
```

### Produce the weather station raster map 
	* (now the netcdf climate has 1/24 degree resolution, i.e. 2.5 minutes [this can be found using the command ncdump -vlat or ncdump -vlon and then calculate the difference between 2 continuous numbers (e.g. the difference between latitudes for 2 cells, found at the bottom of what's printed to the 	screen) to get resolution, and convert the difference to degrees minute-seconds])
	* The central location may be different from the real centroid of the original netCDF grid cell which is fine, because it will search the nearest grid cell in the netCDF data file. However, it's better to set the extent in DMS for aligning purposes. 
	* The coordinates are rounded up from the region boundary, and resolution is from the netcdf file (determined as described above) 
	* Another way to figure out the above conversion is to find a "lat long to DMS" converter online and enter the lat lon for the first grid cell, convert to DMS, record the results, then convert the 2nd grid cell to DMS, then determine the difference between the 2 cells (in DMS; in this case it's 2:30)

```
g.region n=45:00:00N s=44:30:00N w=115:45:00W e=115:15:00W res=00:02:30
```

### generate x & y location for each weather grid cell. 
	* xloc is the x-location (longitude at here), yloc is y-location (latitude). 
	* xmap is the column sequence from left (1) to right (number of columns)
	* ymap if from top (1) to bottom (number of rows).
```
r.mapcalc 'xloc=x()'
r.mapcalc 'yloc=y()'
r.mapcalc 'xmap=col()'
r.mapcalc 'ymap=row()'
```

	* use the following command to get column number
```
r.info xmap
```

	* Weâve created uniq ID for each netCDF grid cell. Here column number is 12. So the id ranges from 1 to total cell numbers from upper-left to lower-right.
```
r.mapcalc "xyid=(ymap-1)*12+xmap"
```

### Set screen height 
	* In this example, 2 m is based on the weather station, which can be found using the command nc dump -h nameofnetcdffile [any temperature file]. It gives information about height in m)
```
r.mapcalc "screen_height=2.0"
```

### Get the elevation & LAI from the projected database to this Lat-Lon projection
```
r.proj input=dem30m_crop location=GRASSjc mapset=PERMANENT -g  
```
	* this is just for getting the information, will print to screen the numbers needed for the next command 
```
g.region n=44:57:46.018675N s=44:32:04.893094N w=115:39:09.594579W e=115:21:33.762274W rows=1599 cols=745
```
			 
### Set the resolution to match other resolution (here is 10 meter to 0.3 second)
```
g.region res=00:00:0.3 -a -p
```

### Reproject the dem to ll projection
`r.proj input=dem30m_crop location=GRASSjc mapset=PERMANENT output=dem30m.orig method=nearest --verbose --overwrite`

### Align the dem to netCDF grid, but keep its own high resolution
```
g.region rast=xyid res=00:00:0.3
r.mapcalc "dem0_3sec=dem30m.orig"
```

### Now process LAI with same procedure above. 
1. If you donât have an LAI map, generate a pseudo layer.
`r.mapcalc "lai0_3sec=3.0"  repeat lines 40-48 if using a real LAI map`
3. Align the watershed boundary
`r.mapcalc "basin0_3sec=basin.jc"`

### Calculate the average elevation, LAI, and screen height for each netCDF grid cell
```
g.region rast=xyid res=00:02:30
r.resamp.stats input=basin.jc output=test method=sum --overwrite
r.mapcalc "basinmask=if(test >= 1, 1)"
g.remove test
r.mask input=basinmask maskcats=1
r.mapcalc "xyid_msk=xyid"
r.resamp.stats input=dem0_3sec output=dem2m30s method=average --overwrite
r.resamp.stats input=lai0_3sec output=lai2m30s method=average --overwrite
r.resamp.stats input=screen_height output=screenheight2m30s method=average --overwrite
```

### output ascii
```
r.out.arc input=xyid_msk output=cellid_msk.asc
r.out.arc input=dem2m30s output=dem_msk.asc
r.out.arc input=lai2m30s output=lai_msk.asc
r.out.arc input=screenheight2m30s output=screen_msk.asc
r.out.arc input=xloc output=xloc.asc
r.out.arc input=yloc output=yloc.asc
```

### Create base station file    
Run [create_base_netcdf](https://github.com/RHESSys/RHESSys/tree/trunk/util/netcdf_data_processes) to create the base station file.    


### Reproject this netCDF grid cell id, i.e. xyid_msk and use it as the zone ID map to generate the worldfile; this defines what patches use each grid cellâs weather data. 
	* Project the zone ID into main GRASS directory:
```
g.gisenv set=LOCATION_NAME=GRASSjc
r.mask -r
r.proj input=xyid_msk location=GRASSjc.netcdf mapset=PERMANENT -g
g.region n=4984440.05963197 s=4928169.01500992 w=599372.3383153 e=637926.80172469 rows=12 cols=12 -p
g.region res=10 -a -p
r.proj input=xyid_msk location=GRASSjc.netcdf mapset=PERMANENT output=temp method=nearest --verbose --overwrite
g.region rast=basin.jcreek res=10
r.mapcalc "netcdf_msk=temp"
g.remove temp
```

* Finally, use this netcdf_msk as base station map to create worldfile. Before doing this, all raster data should be aligned (same extent and resolution).

  
Run gdal steps to convert from netcdf to TIF for one variable.    
Create new GRASS location using TIF file as region/projection.    
Use g.region to set resolution to match your patch map (e.g., 30m).    
Use r.proj to import your full basin extent.    
Use g.region to set region to basin extent.    
Use cxy to generate x and y maps and unique ID map.    
Import dem and lai maps into netcdf location and generate summary statistics by unique grid cell ID.    
Generate screen height map.    
Export cellid, dem, lai, and screen ascii files.    
Generate x and y coord text files.    
Use createbas_netcdf and ascii maps to generate base station file.    
Use r.proj to import the grid cell unique ID map into your main location (where patch map, etc. live).    
Generate worldfile using the unique cell ID map as the zone base station ID map.    

### Example Commands (using DAYMET NetCDF format)    
Steps to convert NetCDF to TIF:    
Get metadata:    
gdalinfo tmax.nc    
gdalinfo NETCDF:tmax.nc:lat    
Replace the coordinates in the ullr below with the ones reported in the metadata (upperleft_x upperleft_y lowerright_x lowerright_Y):    
(projection info below is for DAYMET; replace for other climate inputs)

gdal_translate -of GTiff -a_ullr -535000.000 -672000.000 -347000.000 -895000.000 -a_srs "+proj=lcc +datum=WGS84 +lat_1=25 n +lat_2=60n +lat_0=42.5n +lon_0=100w" NETCDF:"tmax.nc":tmax tmax1980.tif

GRASS processing:    
In GRASS, create a new NetCDF location to match the TIF you just created.    
Import needed maps from your main project GRASS location:    
r.in.gdal input=tmax1980.tif output=tmax80 band=1    
g.region res=100    
r.proj location=grasssf mapset=patch_fullveg input=basin.fullveg output=basin --overwrite    
r.proj location=grasssf mapset=patch_fullveg input=dem30m output=dem --overwrite    
r.proj location=GRASStemp mapset=upforks input=modlaigap_090829 output=modlai --overwrite    

Create unique ID map:    
(example below is for DAYMET at 1000-m resolution)    
g.region rast=tmax80    
cxy -v xmap=xmap1k ymap=ymap1k --overwrite    
r.mapcalc "xy1k=xmap1k+ymap1k"    
g.region rast=basin align=tmax80 res=1000    
r.clump input=xy1k output=uni1k --overwrite

Generate average elevation by unique cell ID and clip grid cells to extent of DEM (matches basin):    
g.region res=100    
r.statistics base=uni1k cover=dem method=average output=dem1k_rc --overwrite    
g.region res=1000    
r.mapcalc "dem1k=@dem1k_rc"    
r.mapcalc "uni1k=if(isnull(dem1k),dem1k,uni1k)"    
r.clump input=uni1k output=uni1k --overwrite

Generate average LAI by unique cell ID:    
g.region res=100    
r.statistics base=uni1k cover=modlai method=average output=lai1k_rc --overwrite    
g.region res=1000    
r.mapcalc "lai1k=@lai1k_rc"    
Generate screen height map:    
(this example sets screen height to 2 m for all grid cells)    
r.mapcalc "two=2.0"    

Output ascii files:    
r.out.arc input=uni1k output=cellid.asc    
r.out.arc input=dem1k output=dem.asc     
r.out.arc input=lai1k output=lai.asc    
r.out.arc input=two output=screen.asc    
Create base station file:    

Generate files for coords table:    
First convert to integer for running statistics (may use multipliers to maintain precision if needed):    
g.region res=1000    
r.mapcalc "xmap1ki=int(xmap1k)"    
r.statistics base=uni1k cover=xmap1ki method=average output=xmap1ki_rc --overwrite    
r.category xmap1ki_rc > id_x.txt    
r.mapcalc "ymap1ki=int(ymap1k)"    
r.statistics base=uni1k cover=ymap1ki method=average output=ymap1ki_rc --overwrite    
r.category ymap1ki_rc > id_y.txt    

Outside of GRASS, merge these two x, y coord text files into one list with: ID XCOORD YCOORD    
The file should look something like:

1 -1609500 -432500    
2 -1608500 -432500    
3 -1607500 -432500    
...
### Run script to make base station file:    
createbas_netcdf cellid.asc lai.asc dem.asc screen.asc id_xy.txt netcdf_base.txt

Your base station file should look something like the sample below. Edit lines 2-12 as needed:

|Input|Description|    
|---------|---------|   
1111| grid_cells    
708  |location_searching_distance (* Max distance that the routine will search for a NetCDF grid cell in native units. This value is for a 1000-m grid cell resolution. *)    
1980 |year_start_index (* In DAYMET, the time index counts up from 1/1/1980. Change this year to start the index at another year (on 1/1/XXXX). *)    
0 |day_offset  (* If you need to offset the day index. There is some issue with NetCDF4 where this should be 1 (left in from orig mingliang code). *)    
1 |leap_year_include   (* Whether or not to include leap year additional days (1=include, 0=clip to 365). *)    
0.001 |precip_multiplier          (* Precip multiplier if needed (e.g., this value converts from NetCDF precip in mm to RHESSys precip in m). *)    
../clim/daymet_netcdf/tmax_19802011.nc| netcdf_tmax_filename          (* Pathname to the Tmax NetCDF file. *)    
tmax| netcdf_var_tmax          (* Variable name for tmax in the NetCDF file. *)    
../clim/daymet_netcdf/tmin_19802011.nc| netcdf_tmin_filename          (* Pathname to the Tmin NetCDF file. *)    
tmin| netcdf_var_tmin          (* Variable name for tmin in the NetCDF file. *)    
../clim/daymet_netcdf/prcp_19802011.nc| netcdf_rain_filename          (* Pathname to the Precip NetCDF file. *)    
prcp| netcdf_var_rain          (* Variable name for precip in the NetCDF file. *)    
1 |base_station_id    
-1609500.000000 |x_coordinate    
-432500.000000| y_coordinate    
1892.823486| z_coordinate    
2.900000 |effective_lai    
2.000000 |screen_height    
2| base_station_id    
-1608500.000000| x_coordinate    
-432500.000000| y_coordinate    
1856.814819 |z_coordinate    
2.900000 |effective_lai    
2.000000 |screen_height    

************************************
Go to your main project GRASS location (where your patch map, etc. live).    
Import necessary maps:    
r.proj location=grass_daymet mapset=PERMANENT input=uni1k output=uni1k --overwrite    
Use this map in the template as the zone base station ID map.    

### Running RHESSys with NetCDF Gridded Climate Data    
Edit your template file to refer to the NetCDF climate base file.

When running RHESSys, use the command line option '-netcdfgrid' and RHESSs will properly deal with your NetCDF gridded climate data.