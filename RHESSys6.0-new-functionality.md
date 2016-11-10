# Instruction for migrating from earlier version (5.X and earlier) to new version (“read by tag”, 6.0) of RHESSys

RHESSys version 6 (rhessys6.0) requires that only specific worldfile state variables be included and organized in a required order, while other state variables will only be recognized by precise name (read by their exact tag) rather than the order in which they appear. Versions prior to rhessys6.0 expected all worldfile state variables to be included and organized in a required order.
 
In versions prior to 6, the name of the worldfile state variable was irrelevant to the RHESSys program, and was only included so a user could identify what the value for a given line corresponded to. For example, RHESSys applied the value on the 11th line under the patch level to the variable root zone storage in the code, regardless of whether the state variable value was labeled as rz_storage or some other version of the name, or even mislabeled as a totally different state variable.  

In this new version, the worldfile is read in a mixed approach. The established hierarchical structure remains unchanged (world, basin, hillslope, zone, patch, stratum), and particular state variables within each section must be included and occur in a mandatory order (these are the required variables). All other state variables within each section are discretionary, and will be recognized by exact name rather than the order in which they appear (optional variables). However, optional state variables that are included must still be associated with the appropriate level of the hierarchical structure (i.e. soil state variables must still be included under the patch level and vegetation variables under the stratum level), although the order of ‘optional’ state variables within a section is not mandatory.

Eliminating a fixed order for all worldfile state variables, as in previous versions, allows developers to add in new state variables as additional functionality is integrated with RHESSys code. Also, this effectively makes state variables recognized by exact name ‘optional’ – so if not included - RHESSys will use the default value in the code for the excluded/missing state variable. This can help to reduce the size of worldfiles, particularly redefine worldfiles, as well as initial worldfiles. 

For those state variables recognized only by name, the name must now be accurate to match the expected name within the code. RHESSys will not recognize ‘optional’ state variables with inaccurate names, and excluded/missing or inaccurately named ‘optional’ state variables will automatically use the default value assigned in the code. For some of the required/ordered state variables, the name has been changed slightly to make it more descriptive and unique to the associated spatial level. Note: there is one required name change to the _stratum hierarchal level, the new name is now _canopy_strata.

A template to create a primary worldfile can now consist of just the header, each of the spatial hierarchy levels, and those state variables required for each level. An ‘optional’ state variable must only be included if a value other than the default is desired for that variable. However, new worldfiles created from an output_current_state TEC event will include all state variables.

See the attached table for state variables that are required or optional in a primary worldfile, the accurate names, and the default values for optional state variables. 

RHESSys version X is not backward compatible with worldfiles created with RHESSys 5.X and earlier due to incompatible state variable names. Therefore, older worldfile state variable names must be ‘corrected’ for compatibility with the new version. This can be done either by: 1) by running a short simulation with rhessys5.20 and outputting a corrected worldfile, or 2) applying an AWK script to older worldfiles.    
<br>
### 1. Transform a worldfile from an earlier version to the new version by running a short simulation
A short simulation can be used to output a new worldfile with the correct state variable names for use with RHESSys X. Run a simulation with rhessys5.20 using the ‘old’ worldfile as input, and include an output_current_state event in the tecfile to output a new worldfile with the updated state variable names. This can be a short simulation so that the run will have limited effects on the state variable values. For example: day 1 is the start date of the simulation (i.e. –st 2009 10 1 1 on RHESSys command line), the TEC event occurs on day 2 (i.e. 2009 10 2 1 output_current_state in the tecfile), day 3 is the end date of the simulation (i.e. –ed 2009 10 3 1 on RHESSys command line). The new worldfile will have the same name as the input worldfile, with a date extension appended to it. For example, if the input worldfile name were world.watershed, using the above short run example, the output worldfile name would be world.watershed.Y2009M10D2H1. Change the worldfile name to something meaningful and it should now be ready for use with the new RHESSys X version.
<br>
### 2. Transform a worldfile from an earlier version to the new version with an AWK script
Apply the AWK script transform_world_names.awk to the ‘old’ worldfile to correct the state variable names for use with the new RHESSys X version, without affecting state variable values. Execute as follows:

U> awk –f transform_world_names.awk < world.watershed > world.newname    
 

Note: For this AWK script to work, the ‘old’ state variable names in the AWK script must match the names in your ‘old’ worldfile – the worldfile you are trying to change (i.e. world.watershed in the example above).    
For example, this line in the AWK script:    
($2 == "east_horizon") {printf("%f      %s\n",$1,$2="e_horizon"); a=1;}    
  
tells the program to look for the text “east_horizon” and change it to “e_horizon”.
 
In most cases, the names in the AWK script will match the names of existing worldfiles – as they were taken from standard ‘old’ state variable names. In some cases a few state variable names have fluctuated from worldfile to worldfile, i.e. the ‘old’ name may be soil_default or it may be soil_default_ID, landuse_default or landuse_default_ID. This AWK script accounts for both of those possibilities. However, if you made any changes to the state variable names for some reason, you will need to change the name in the AWK file accordingly. 

## Redefine world events with new RHESSys version X    
With RHESSys version X, the template used to redefine the composition of a worldfile (i.e. reduce C & N stores, change the vegetation type, include development) can now just include each of the hierarchal levels, the n_basestations state variable under each level, and the base_station_ID under the zone level. You must only include the optional state variable(s) where you want a change to occur. 

For example, if you simply want to change the vegetation cover fraction of each spatial unit in the watershed, you would only need to include the cover_fraction optional state variable with the new value - and all other optional state variables can be excluded. This will greatly reduce the size of the redefine worldfile created from the redefine template, as only the required state variables and the state variable being changed will be included for each unit across the landscape. In the case where you may have many redefine world events during a simulation (i.e. perhaps you are introducing additional development over time, or assimilating data from another source like remote sensing, which would require multiple redefine worldfiles), this will minimize the size of the multiple redefine worldfiles. This can be very important when working on large watersheds, where large worldfiles can consume hard drive space.

If no change is being applied to the required state variables (base_station_ID and n_basestations), give them a value of -9999 to keep the original value. List the new value (or map of values) for the optional state variables where a change is to occur.

Example redefine template:  

|-------|--------|--------|--------|
|_world |basin.map|1|Required|
  
    _world   basin.map   1     	                                     Required hierarchal level  
  
       _basin   basin.map   1  	                                     Required hierarchal level 
   
           n_basestations   value   -9999      	                     Required state variable 
   
           _hillslope   hill.map   1   	                             Required hierarchal level  
  
                n_basestations   value   -9999 	                     Required state variable   
 
                 _zone   zone.map   1  	                             Required hierarchal level 
   
                     n_basestations   value   -9999    	             Required state variable 
   
                     base_station_ID   value   -9999   	             Required state variable  
  
                      _patch   patch.map   1   	                     Required hierarchal level  
  
                           n_basestations   value   -9999      	     Required state variable  
  
                           _stratum   patch.map   1    	             Required hierarchal level  
  
                                 cover_fraction   value   .5   	     *Optional state variable*  
  
                                 n_basestations   value   -9999	     Required state variable    


Example: If you wanted to reduce C&N vegetation stores, as in the case of fire/clearing, then you would include each of the _canopy_strata C&N state variables with the new value, or map of values. However, you would not need to include optional state variables from any of the other hierarchal levels.

The process of generating a redefine worldfile remains unchanged - run Grass To World (g2w) and include the No Header (-nh) option. The required naming format of the redefine worldfile remains the same – it must be the name of the worldfile you are redefining appended by the date the redefine is to occur, in standard RHESSys date format (Year Month Day Hour). 
For example, if your worldfile is called world.watershed, and you want the redefine event to occur on 8/15/2009 - then to create the redefine worldfile from the redefine template, in GRASS run the command:

G> g2w –nh –t template.redef –w worldfile_watershed.Y2009M8D15H1

Application of the redefine event remains unchanged – include a redefine TEC event in the tecfile with the date matching the date appended to the redefine worldfile, i.e. in the tecfile include:    
2009 8 15 1 redefine_world
