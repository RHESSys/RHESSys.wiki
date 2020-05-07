[RHESSys with Fire Spread and Fire Effects](https://github.com/RHESSys/RHESSys/wiki/RHESSys-with-Fire-Spread-and-Fire-Effects)    


### Compiling RHESSys-WMFire    
1. If it does not already exist - add a directory named _**lib**_ to your RHESSys code files. It should be added at the same level as _**rhessys**_ and _**util**_.    
(i.e. if you [cloned the RHESSys code files](https://github.com/RHESSys/RHESSys/wiki/How-to-get-RHESSys#clone-via-github-client) to create the rhessys_git directory on your local computer - then the RHESSys code files are within the rhessys_git directory. Navigate to the rhessys_git directory and create the new subdirectory _**lib**_ within rhessys_git.)    
2. See instructions for generating the WMFire library (libwmfire.dylib or libwmfire.so) [here](https://github.com/RHESSys/RHESSys/blob/develop/util/FIRE/readme_boost_install_directions.txt)
3. Once **libwmfire.dylib** is created, copy it to the **lib** directory described above.    
4. Also, in order to run RHESSys-WMFire, copy libwmfire.dylib to the directory where you call the rhessys command line (if following our standard directory structure, copy it to the scripts directory. The libwmfire.dylib library must reside in the directory where you call the RHESSys command line when running with fire spread).        
5. When you compile RHESSys-WMfire with the _make wmfire='T'_ command, the resulting RHESSys executable will be given the same name as if it was compiled without WMFire (i.e. rhessys7.1.1). You may want to rename the rhessys executable compiled with WMFire to distinguish it from versions compiled without fire, i.e. rhessys7.1.1fire.    

### Running RHESSys-WMFire    

1. Export the patch and DEM maps as ascii files. Null values must be exported as -9999. (i.e. if exporting from GRASS gis: r.out.ascii input=dem output=dem.asc dp=0 null=-9999)    
2. Note the number of rows and columns in the header information of the patch and DEM map ascii files you exported (you will need this information for the fire definition file).    
3. Delete the header information from the exported map ascii files.    
4. Edit the fire.def file parameters **n_rows** and **n_cols** to include the correct information for rows/columns that you noted from the header information of the patch/DEM map ascii files.    
5. In fire.def file, edit the following wind parameters:    

Parameter|Description|Unit
---------|-----------|----
mean_log_wind |mean of the log of windspeeds| m/s
sd_log_wind |standard deviation of the log of windspeeds|
mean1_rvm |this and the next four rows involve estimating empirical bimodal circular distributions for wind direction|
mean2_rvm||
kappa1_rvm||
kappa2_rvm||
p_rvm||
mean_ign |mean number of ignitions tested per month|
ran_seed |0 for true random seed, > 0 integer for fixed random seed--meaning deterministic and repeatable outputs|
calc_fire_effects |0=no fire effects, 1=calculate fire effects. If set to 0 - fires spread, but do not change RHESSys variables|
  
6. Add the state variable fire_parm_ID into the worldfile - it must be included in the patch level, immeadiatly after the landuse_parm_ID state variable. Assign the fire_parm_ID value to match the ID assigned in the fire.def file.    
    
    1.0 fire_parm_ID (in the worldfile)   
    matches    
    1.0 ID (in the fire.def file)    

7. In the worldfile header file, include the path to the fire.def file, before the path to the climate base station.  
  
     1    
     ../defs/veg_conifer.def    
     1    
     ../defs/fire.def    
     1    
     ../clim/base_station    

8. On RHESSys command line, include the command line option -firespread followed by the cell resolution for patch and DEM maps. This does NOT have to match the patch unit resolution itself (i.e. you may have 90 meter patch units, or a mix of patch sizes - but the spatial resolution of the map is still 30).    

    -firespread 30 ../spatial/patch.txt ../spatial/dem.txt    

    where 30 is the patch/DEM spatial resolution, and the ascii files patch.txt and dem.txt are in a directory named spatial.    
9. At this time, fire output is only available at an annual temporal level.    
To generate Fire Effects model output:

* On the command line include -f    
* In the TEC file include: print_yearly_on & print_yearly_growth_on    

This with generate 2 output files for annual results:    

* Fire.yearly    
* Grow_fire.yearly    

See output variables [here](https://github.com/RHESSys/RHESSys/wiki/Fire-output/_edit)    
10. There are several new associated fire effect parameters in the vegetation definition files.    

Parameter|Description|Unit
|--------|-----------|----|
understory_mort||    
consumption||    
overstory_mort_k1||    
overstory_mort_k2||    
epc.resprout_leaf_carbon||    








