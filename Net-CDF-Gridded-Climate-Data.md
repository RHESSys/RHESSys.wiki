### NetCDF Gridded Climate Data    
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