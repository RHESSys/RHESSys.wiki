[About RHESSys/Fire Spread/Fire Effects](https://github.com/RHESSys/RHESSys/wiki/RHESSys-with-Fire-Spread-and-Fire-Effects)    

1. [Compile RHESSys-WMFire](#compiling-rhessys-wmfire)    
1. [Calculate Fire Return Interval](https://github.com/RHESSys/RHESSys/wiki/Information#fire-definition-file-parameter-mean_ign)    
1. [Set parameter values in Fire definition file](https://github.com/RHESSys/RHESSys/blob/develop/FIRE/EstimateWindDistrExample.R)    
     [Fire parameters](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files#fire-definition-file-parameters) 
1. [Run RHESSys-WMFire](#running-rhessys-wmfire)    




### Compiling RHESSys-WMFire    
1. If it does not already exist - add a directory named _**lib**_ to your RHESSys code files. It should be added at the same level as _**rhessys**_ and _**util**_.    
(i.e. if you [cloned the RHESSys code files](https://github.com/RHESSys/RHESSys/wiki/How-to-get-RHESSys#clone-via-github-client) in order to create the rhessys_git directory on your local computer - then the RHESSys code files are within the rhessys_git directory. Navigate to the rhessys_git directory and create the new subdirectory _**lib**_ within the rhessys_git directory.)    
2. Instructions for generating the WMFire library are included with the RHESSys code download, in the rhessy_git/FIRE directory: [readme_boost_install_directions.txt](https://github.com/RHESSys/RHESSys/blob/develop/FIRE/readme_boost_install_directions.txt). Or see instructions for generating the WMFire library (libwmfire.dylib or libwmfire.so) [here](https://github.com/RHESSys/RHESSys/blob/develop/FIRE/readme_boost_install_directions.txt)   


> ⚠️ **IMPORTANT: you must generate the WMFire library (libwmfire.dylib) specific to the branch you are working on.    
i.e. if you are running the develop version of RHESSys-WMFire you must generate libwmfire.dylib for that branch of code, then if you switch to a different branch (or version update) of the RHESSys-WMFire code you must re-generate libwmfire.dylib for that branch/version of the code.
Repeat/Redo the 'b2, b2 clean, and b2 release' commands whenever you switch to a new branch or update the branch you are using (if changes were made to WMFire).    
Make sure you have the associated libwmfire.dylib within the directory where RHESSys-WMFire is being called (i.e. the scripts directory). (if running the develop version of RHESSys-WMFire in the scripts directory, then make sure the libwmfire.dylib within the scripts directory was generated for that branch of the code).**    



ℹ️  NOTE - To run bootstrap.sh in a terminal window, at the terminal command prompt type    

        > ./bootstrap.sh.    

(👉  if using a more recent version of boost - after running bootstrap.sh you may not have the 'bjam' executable in your boost folder - use the 'b2' executable instead to generate the libwmfire.dylib file.)         
   
3. Once **libwmfire.dylib** is generated, copy it to the **lib** directory described above.    
4. Also, in order to run RHESSys-WMFire, copy libwmfire.dylib to the directory where you call the rhessys command line (if following our standard directory structure, copy it to the scripts directory. The libwmfire.dylib library must reside in the directory where you call the RHESSys command line when running with fire spread).        
5. When you compile RHESSys-WMfire with the _make wmfire='T'_ command, the resulting RHESSys executable will be given the same name as if it was compiled without WMFire (i.e. rhessys7.5). You may want to rename the rhessys executable compiled with WMFire to distinguish it from versions compiled without fire, i.e. rhessys7.5fire.    


>⚠️ NOTE: On Linux - if you try to compile and get an error that random.hpp cannot be found, then add this as a new line under the **< warnings-as-error > off** line in the jamfile.jam file:
>- < include >/glade/u/apps/ch/opt/boost/1.74.0/include    
>- After the < include > is a global path to the boost libraries on the local machine and should be edited for your machine. 



### Running RHESSys-WMFire    
At this time, the firespread model works with the standard implementation of the model - as of 6/1/2023 the Multiscale Routing implementation is under testing and will be ready very soon.    

1. Export the patch, DEM, hillslope, and zone maps (that were used to generate the worldfile that will be used to run RHESSys with WMFire) as _**ascii**_ files.    
Null values MUST be exported as -9999; i.e. if exporting from GRASS gis:    
r.out.ascii input=dem output=dem.asc dp=0 null=-9999    
Give each of these ascii files the same prefix followed by the raster type, i.e. HJA.dem, HJA.patch, HJA.hillslope, HJA.zone - making it a 'set' of spatial files.    
Note: RHESSys7.4 only uses the patch & DEM maps, RHESSys7.5 uses all four maps    
2. Note the number of rows and columns in the header information of the exported raster ascii files (these should be the same numbers for all maps - you will need this information for the fire definition file).    
3. Delete the header information from the exported raster ascii files.    
4. Edit the [fire.def](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files#fire-definition-file-parameters) file parameters **n_rows** and **n_cols** to include the accurate information for the number of rows/columns of the exported raster ascii files (noted from the header information).    
5. In the [fire.def](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files#fire-definition-file-parameters) file, edit the wind parameter values for    
    **mean_log_wind, sd_log_wind, mean1_rvm, mean2_rvm, kappa1_rvm, kappa2_rvm, p_rvm, wind_shift**.    
An R(studio) script - [EstimateWindDistrExample.R](https://github.com/RHESSys/RHESSys/blob/develop/FIRE/EstimateWindDistrExample.R) contains tools to calculate the necessary wind parameter values. EstimateWindDistrExample.R is included in the util/FIRE subdirectory included with the RHESSys code download.     
6. Add the state variable **fire_parm_ID** into each patch of the worldfile - it must be included within the patch level, immediately after the **landuse_parm_ID** state variable. The **fire_parm_ID** state variable value must match the **fire_parm_ID** value assigned in the **fire.def** file, i.e.:    
    
    1.0 fire_parm_ID (in the worldfile)   
    matches    
    1.0 fire_parm_ID (in the fire.def file)    

    This can be done in R(studio) or with the add_fireparm_var.awk script included with the RHESSys code files 
    download under [util/awk_scripts](https://github.com/RHESSys/RHESSys/tree/develop/util). (If you have a large 
    worldfile, it may take considerable time to read it into R(studio), so may be faster to use the awk script.)    
    To apply the awk script and add the fire_parm_ID to a worldfile:    
    > awk -f add_fireparm_var.awk < worldfile_to_add_to > worldfile_with_fireparm_added    
 
    
7. (Format for RHESSys**7.4** compiled with WMFire) In the worldfile header file, include the path to the fire.def file, before the path to the climate base station.  
  
Worldfile Header Entry|Description    
|----|-----------|    
1 | number of basin definition files    
../defs/basin.def | path to and name of basin definition file    
1 | number of hilllsope (subbasin) definition files    
../defs/hillslope.def | path to and name of hillslope definition file     
1 | number of zone definition files    
../defs/zone.def | path to and name of zone definition file     
1 | number of patch (soil) definition files    
../defs/soil_sandyloam.def | path to and name of soil definition file(s)    
1 | number of landuse definition files    
../defs/landuse.def | path to and name of landuse definition file      
2 | number of vegetation definition files    
../defs/veg_conifer.def | path to and name of vegetation definition file 
../defs/veg_shrub.def | path to and name of vegetation definition file    
**1** | number of fire definition files    
**../defs/fire.def** | path to and name of fire definition file    
1 | number of climate base station files    
../clim/climate_base | path to and name of climate base station    

    
7. (Format for RHESSys**7.5** compiled with WMFire) In the worldfile header file, include the path to the fire.def file, and the path to the set of raster ascii files - before the path to the climate base station.  
  
Worldfile Header Entry|Description    
|----|-----------|    
1 | number of basin definition files    
../defs/basin.def | path to and name of basin definition file    
1 | number of hilllsope (subbasin) definition files    
../defs/hillslope.def | path to and name of hillslope definition file     
1 | number of zone definition files    
../defs/zone.def | path to and name of zone definition file     
1 | number of patch (soil) definition files    
../defs/soil_sandyloam.def | path to and name of soil definition file(s)    
1 | number of landuse definition files    
../defs/landuse.def | path to and name of landuse definition file      
2 | number of vegetation definition files    
../defs/veg_conifer.def | path to and name of vegetation definition file 
../defs/veg_shrub.def | path to and name of vegetation definition file    
**1** | number of fire definition files    
**../defs/fire.def** | path to and name of fire definition file    
**1** | num_fire_prefix    
**../spatial/HJA** | path to and ascii raster set prefix 
1 | number of climate base station files    
../clim/climate_base | path to and name of climate base station

8. Make sure the dynamic library _**libwmfire.dylib**_ is in the directory where you will run the RHESSys command line from (i.e. the scripts directory). Include the following line before the RHESSys system call (i.e. before the RHESSys command line script):    
export LD_LIBRARY_PATH=.    
(see example below next step)    

If running RHESSys in R, then run the following line:    
> system("export LD_LIBRARY_PATH=.")    
before     
> system(run_rhessys)


9. (Format for RHESSys**7.4** compiled with WMFire) On the RHESSys command line, include the command line option **-firespread** followed by the spatial resolution of the model setup (i.e. generally the resolution of the DEM the model is set up with: 10m, 30m, etc.. This is NOT the size of the patch unit itself - i.e. you may have 90 meter patch units, or a mix of patch sizes - but the spatial resolution of the map is still 30), and the path to & name of the patch/dem ascii maps    
(**IMPORTANT!** The PATCH ascii map must be listed on the command line FIRST followed by the DEM ascii map):     

```
    -firespread 30 ../spatial/HJA.patch ../spatial/HJA.dem    
```

where 30 is the patch/DEM spatial resolution, and the ascii files _HJA.patch_ and _HJA.dem_ are in a directory named _spatial_.    

Example script run with firespread:  

```
export LD_LIBRARY_PATH=.    
rhessys7.4fire -t ../tecfiles/tec.fire -w ../worldfiles/example.world -whdr ../worldfiles/example.hdr -r ../flowtables/example.flow -st 1990 10 1 1 -ed 2000 10 1 1 -pre ../out/example -s 3.1 291.8 -sv 3.1 291.8 -svalt 1.3 0.79 -gw 0.18 0.29 -b -g -firespread 30 ../spatial/Prefix.patch ../spatial/Prefix.dem    
```

Note: the -s (m/K), -sv (m/K vertical), -svalt (pore size index/psi air entry), -gw (groundwater 1&2) command line options are not necessary if the values for those parameters are set explicitly in the def files.    
Note: the -b (or -h, -z, -p, -c) command line option(s) are not necessary when using [Output Filters](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering) - where the level of spatial output is listed in the output filter - but DO continue to include the -g option on the command line for dynamic growth.        

Example script run with firespread - where parameter values are explicitly set in def files and Output Filter is used to designate spatial level of output desired:  

```
export LD_LIBRARY_PATH=.    
rhessys7.4fire -t ../tecfiles/tec.fire -w ../worldfiles/example.world -whdr ../worldfiles/example.hdr -r ../flowtables/example.flow -st 1990 10 1 1 -ed 2000 10 1 1 -pre ../out/example -of ../tecfiles/filter.yml -g -firespread 30 ../spatial/Prefix.patch ../spatial/Prefix.dem    
```


9. (Format for RHESSys**7.5** compiled with WMFire) On the RHESSys command line, include the command line option **-firespread** followed by the spatial resolution of the model setup (i.e. generally the resolution of the DEM the model is set up with: 10m, 30m, etc... This is NOT the size of the patch unit itself - i.e. you may have 90 meter patch units, or a mix of patch sizes - but the spatial resolution of the map is still 30).    
(as of RHESSys version 7.5 the ascii raster maps do NOT need to be included on the command line with the **-firespread** option, the maps are instead referred to in the worldfile header via the path to and name of the prefix of the four ascii rasters).    

Example script run with firespread - where parameter values are explicitly set in def files and Output Filter is used to designate spatial level of output desired:  

```
export LD_LIBRARY_PATH=.    
rhessys7.5fire -t ../tecfiles/tec.fire -w ../worldfiles/example.world -whdr ../worldfiles/example.hdr -r ../flowtables/example.flow -st 1990 10 1 1 -ed 2000 10 1 1 -pre ../out/example -of ../tecfiles/filter.yml -g -firespread 30     
```

10. At this time, [fire effects output](https://github.com/RHESSys/RHESSys/wiki/Fire-output) is only available at an annual temporal level.    
To generate Fire Effects model output:

* On the command line include -f    
* In the TEC file include: print_yearly_on & print_yearly_growth_on    

This with generate 2 [output files](https://github.com/RHESSys/RHESSys/wiki/Fire-output) for annual results:    

* Fire.yearly    
* Grow_fire.yearly    

  

10. There are several new associated fire effect parameters in the vegetation and patch definition files.    

**Vegetation definition file:**

Parameter|Description|Unit|Default value
|--------|-----------|----|----|
understory_mort|||    
consumption|||    
overstory_mort_k1|||    
overstory_mort_k2|||    
epc.resprout_leaf_carbon|||    

**Patch Definition File:**

Parameter|Description|Unit|Default value
|--------|-----------|----|----|    
overstory_height_threshold|||    
understory_height_threshold|||    









