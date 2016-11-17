### Compatibility issues    
1. RHESSys6.0 is not backward compatible with previous versions of the worldfile.    
1. You must use one of the below methods to correct your existing/older worldfile to make it compatible with the rhessys6.0 version.    
1. If you are creating a new worldfile - be sure to generate it with the new version of g2w in the 6.0 release.    
(i.e. you will need to compile g2w/rat in the rhessys6.0 release, and use this new executable to generate a new worldfile).    
(note that worldfiles created with the 6.0 release are backward compatible with previous version of rhessys - as long as ALL state variables are included).

### What's new at a glance   
* Name identifying the vegetation hierarchal level has been changed from  <b>_stratum</b>  to  <b>_canopy_strata</b>    
* Many state variables are now optional for inclusion       
* Only particular state variables are required to be present in a worldfile and in a particular order    
* Optional state variables are recognized by an exact name rather than expected order    
* Optional state variables that are excluded from a worldfile will be assigned the default value set within the code        (however in the case of a redefine worldfile, values from the worldfile being redefined will be maintained - except where a change is applied)   
* Redefine worldfile can contain only required state variables and the state variable(s) where change is desired - greatly reducing the size of redefine worldfiles    


## Instruction for migrating from earlier version (5.X and earlier) to new version (6.0 “read by tag”) of RHESSys

RHESSys version 6 (rhessys6.0) requires that only specific worldfile state variables be included and organized in a required order, while other state variables will only be recognized by precise name (read by their exact tag) rather than the order in which they appear. Versions prior to rhessys6.0 expected all worldfile state variables to be included and organized in a required order.
 
In versions prior to 6, the name of the worldfile state variable was irrelevant to the RHESSys program, and was only included so a user could identify what the value for a given line corresponded to. For example, RHESSys applied the value on the 11th line under the patch level to the variable _root zone storage_ in the code, regardless of whether the state variable value was labeled as _rz_storage_ or some other version of the name, or even mislabeled as a totally different state variable.  

In this new version, the worldfile is read in a mixed approach. The established hierarchical structure remains unchanged (_world, basin, hillslope, zone, patch, stratum_), and particular state variables within each section must be included and occur in a mandatory order (these are the required variables). All other state variables within each section are discretionary, and will be recognized by exact name rather than the order in which they appear (optional variables). However, optional state variables that are included must still be associated with the appropriate level of the hierarchical structure (i.e. soil state variables must still be included under the _patch_ level and vegetation variables under the _canopy_strata_ level), although the order of ‘optional’ state variables within a section is not mandatory.

Eliminating a fixed order for all worldfile state variables, as in previous versions, allows developers to add in new state variables as additional functionality is integrated with RHESSys code. Also, this effectively makes state variables recognized by exact name ‘optional’ – so if not included - RHESSys will use the default value in the code for the excluded/missing state variable (except in the case of a redefine worldfile, which will use values from the worldfile that is being redefined). This can help to reduce the size of worldfiles, particularly redefine worldfiles, as well as initial worldfiles. See the table below for required/optional state variables and the default value. 

NOTE: The default value for most of the soil, litter, and vegetation state variable values is 0. Therefore, if you choose not to include soil, litter, and vegetation state variables in an initial worldfile, your model will effectively be starting with no carbon/nitrogen stores for soil, litter, or vegetation. If you want to 'warm' start your model, i.e. effectively start it with some carbon/nitrogen stores, you will need to include those state variables with the respective values.

For those state variables recognized only by name, the name must now be accurate to match the expected name within the code. RHESSys will not recognize ‘optional’ state variables with inaccurate names, and excluded/missing or inaccurately named ‘optional’ state variables will automatically use the default value assigned in the code. For some of the required/ordered state variables, the name has been changed slightly to make it more descriptive and unique to the associated spatial level. Note: there is one required name change to the vegetation hierarchal level, the identifier <b>_stratum</b> has been changed to the new name <b>_canopy_strata</b>.

A template to create a primary worldfile can now consist of just the header, each of the spatial hierarchy levels, and those state variables required for each level. An ‘optional’ state variable must only be included if a value other than the default is desired for that variable. NOTE: new worldfiles produced by an _output_current_state_ TEC event will print out all state variables.    
Therefore, while user can control the size of an input worldfile, output worldfiles will automatically contain everything.

See the attached table for state variables that are required or optional in a primary worldfile, the accurate names, and the default values for optional state variables. 

RHESSys version 6 is not backward compatible with worldfiles created with RHESSys 5.X and earlier due to incompatible state variable names. Therefore, older worldfile state variable names must be ‘corrected’ for compatibility with the new version. This can be done either by: 1) running a short simulation with rhessys5.20 and outputting a corrected worldfile, or 2) applying an AWK script to older worldfiles that will correct the names.    
<br>
### 1. Transform a worldfile from an earlier version to the new version by running a short simulation    
A short simulation can be used to output a new worldfile with the correct state variable names for use with RHESSys 6.     Run a simulation with rhessys5.20 using the ‘old’ worldfile as input (the worldfile you need to correct), and include an _output_current_state_ event in the _tecfile_ to output a new worldfile with the updated state variable names. This can be a short simulation so that the run will have limited effects on the state variable values. For example: 
   
1. day 1 is the start date of the simulation (i.e. –st 2009 10 1 1 on RHESSys command line)    
2. the TEC event occurs on day 2 (i.e. 2009 10 2 1 output_current_state in the tecfile)    
3. day 3 is the end date of the simulation (i.e. –ed 2009 10 3 1 on RHESSys command line)   
     
The new output worldfile will have the same name as the input worldfile, with a date extension appended to it.    
For example, if the input worldfile name were _world.watershed_, using the above short run example, the output worldfile name would be _world.watershed.Y2009M10D2H1_. Change the output worldfile name to something meaningful (i.e. world.watershed.v6), and it should now be ready for use with the new RHESSys 6 version.
<br>

### 2. Transform a worldfile from an earlier version to the new version with an AWK script
Apply the AWK script _transform_world_names.awk_ to the ‘old’ worldfile to correct the state variable names for use with the new RHESSys 6 version, without affecting state variable values.    
The _transform_world_names.awk_ file is included with the rhessys6.0 version of the code, under the util/awks directory (i.e. when code is checked out as rhessys_git, it is found under rhessys_git/util/awks.    
   
Execute the awk file as follows:

U> awk –f transform_world_names.awk < world.watershed > world.newname    
 

Note: For this AWK script to work, the ‘old’ state variable names in the AWK script must match the names in your ‘old’ worldfile – the worldfile you are trying to change (i.e. world.watershed in the example above).    
For example, this line in the AWK script:    
($2 == "east_horizon") {printf("%f      %s\n",$1,$2="e_horizon"); a=1;}    
  
tells the program to look for the text “east_horizon” and change it to “e_horizon”.
 
In most cases, the names in the AWK script will match the names of existing worldfiles – as they were taken from standard ‘old’ state variable names. In some cases a few state variable names have fluctuated from worldfile to worldfile, i.e. the ‘old’ name may be soil_default or it may be soil_default_ID, landuse_default or landuse_default_ID. This AWK script accounts for both of those possibilities. However, if you made any changes to the state variable names for some reason, you will need to change the name in the AWK file accordingly. 
<br>
<br>

## Redefine world events with new RHESSys version 6    
With RHESSys version 6, the _template_ used to redefine the composition of a worldfile (i.e. reduce Carbon & Nitrogen stores (clearing, fire), change the vegetation type, include development) can now just include each of the hierarchal levels, the required state variables under each level, and only those optional state variable(s) where you want a change to occur. 

For example, if you simply want to change the vegetation cover fraction of each spatial unit (patch) in the watershed, you would only need to include the required state variables and the optional state variable _cover_fraction_ with the new value - and all other optional state variables can be excluded. This will greatly reduce the size of the redefine worldfile created from the redefine template, as only the required state variables and the state variable being changed will be included for each unit across the landscape. In the case where you may have many redefine world events during a simulation (i.e. perhaps you are introducing additional development over time, or assimilating data from another source like remote sensing, which would require multiple redefine events and redefine worldfiles), this will minimize the size of the multiple redefine worldfiles. This can be very important when working on large watersheds, where large worldfiles can consume a large amount of hard drive space.

If no change is being applied to the <b>required</b> state variables, assign them the negative number <b>-9999</b> to keep the original value. List the new value (or map name that contains the values) for the optional state variables where a change is to occur.

Example redefine template (where the only change is to the vegetation cover fraction): 

  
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
  
                    ------>     cover_fraction   value   .5          Optional state variable    <------    
  
                                 n_basestations   value   -9999	     Required state variable    


Example: If you wanted to reduce C & N vegetation stores, as in the case of fire/clearing, then you would include each of the <b>_canopy_strata</b> C & N state variables with the new value, or map of values. However, you would not need to include optional state variables from any of the other hierarchal levels.

The process of generating a redefine worldfile remains unchanged - run Grass To World (g2w) and include the No Header (-nh) option. The required naming format of the redefine worldfile remains the same – it must have the same name as the worldfile you are redefining  - appended by the date the redefine is to occur, in standard RHESSys date format (Year Month Day Hour).     
For example, if the worldfile you will be applying a redefinition to is called _world.watershed_, and you want the redefine event to occur on 8/15/2009 - then to create the redefine worldfile from the redefine template, in GRASS run the command:

G> g2w –nh –t template.redef –w worldfile.watershed.Y2009M8D15H1

Application of the redefine event remains unchanged – include a redefine TEC event in the _tecfile_ with the date matching the date appended to the redefine worldfile, i.e. in the _tecfile_ include:    
2009 8 15 1 redefine_world