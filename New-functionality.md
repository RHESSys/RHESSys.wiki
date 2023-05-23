## RHESSys-MSR    
[MultiScale Routing](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing)    
Allows for finer scale lateral water and nutrient transport driven by land cover heterogeneity rather than topographic gradients    

## RHESSys7.0 new functionality

[State Variables](#worldfile-contents)

##### Flowtable     
* Older _**[Flowtables](https://github.com/RHESSys/RHESSys/wiki/Flowtable)**_ are not compatible with RHESSys 7.0 - a new flowtable must be generated with CreateFlownet.R ([RHESSysPreprocessing package](https://github.com/RHESSys/RHESSys/wiki/Worldfile#rhessys-preprocessing-in-r))    
Or - you may be able to convert an older flowtable to the new format with the [convert_flowtable.R](https://github.com/RHESSys/RHESSysPreprocessing/blob/master/R/convert_flowtable.R) function in the RHESSysPreprocessing package.   

##### Hillslope level     
* Starting with rhessys7.0 - we now use a sub-basin map rather than a hillslope map to define the **_hillslope** level in the **template/worldfile** (the legacy name __hillslope_ will continue to be used to define this spatial level). For example (following our established tradition of defining sub-basins & hillslopes (which is just the two sides of the sub-basin) in GRASS GIS - our procedure has been to use r.watershed to create a sub-basin map (i.e. b.t1000) and a hillslope map (i.e. h.t1000), and then to use that hillslope map (i.e. h.t1000) to define the **_hillslope** level in the template. With the advent of rhessys7.0, users should now use the sub-basin (i.e. b.t1000) map to define the **_hillslope** level - so it is compatible with the newer method of routing water).    
NOTE - one of the hesitations of moving from an older version of the worldfile may be that the old worldfile state variables are already 'spun-up' and stable. Recommend generating a new wordfile compatible with rhessys7.0, then using the state variable values from the old worldfile to initialize the new worldfile.

## RHESSys6.0 new functionality

With the **MASTER** version of RHESSys 6.0, older worldfiles and flowtables can be used - HOWEVER - the worldfile must be transformed for compatibility as described below for [Read by tag](#worldfile-read-by-tag---required-for-use-with-rhessys60) functionality.

## RHESSysPreprocessing package     
Generate the worldfile and flowtable in Rstudio with the [RHESSysPreprocessing package](https://github.com/RHESSys/RHESSys/wiki/Worldfile#rhessys-preprocessing-in-r) (no need to use the GRASS/RHESSys interface programs g2w and cf).    
This allows users to use the GIS program of their choice and eliminates the requirement to install and learn GRASS GIS.

## Worldfile Read by tag - required for use with rhessys6.0 and above
1. [Compatibility](#compatibility-issues)    
2. [What's New](#what-is-new-at-a-glance)    
3. [What's Different - read all about it](#what-is-different)    
4. [How to transform a worldfile](#transform-worldfile)    
5. [Worldfile Contents](#worldfile-contents)    
6. [Redefining a worldfile](#redefine)    
7. [Redefine Template](#redefine-template)

### Compatibility issues    
1. RHESSys6.0 is not backward compatible with previous versions of the worldfile.    
1. You must use one of the below methods to correct your existing/older worldfile to make it compatible with the rhessys6.0 version.    
1. If you are creating a new worldfile - you should generate it with the new RHESSysPreprocessing R package;    
If you do use the older methods - be sure to generate it with the new version of g2w in the rhessys 6.0 version release    
(i.e. you will need to compile g2w/rat from the rhessys6.0 release, and use the new g2w executable to generate a new worldfile).    
(note that worldfiles created with the 6.0 release ARE backward compatible with previous version of RHESSys - as long as ALL state variables are included).

### What is new at a glance   
* Name identifying the vegetation hierarchal level has been changed from  __stratum_  to  __canopy_strata_    
* Many state variables are now optional for inclusion       
* Only particular state variables are required to be present in a worldfile and in a particular order    
* Optional state variables are recognized by an exact name rather than expected order    
* Optional state variables that are excluded from a worldfile will be assigned the default value set within the code        (however in the case of a redefine worldfile, values from the worldfile being redefined will be maintained - except where a change is applied)   
* Redefine worldfile can contain only required state variables and the state variable(s) where change is desired - greatly reducing the size of redefine worldfiles    

### What is Different    
#### Instruction for migrating from earlier version (5.X and earlier) to new version 6.0 (“read by tag”) of RHESSys    

Versions of RHESSys prior to rhessys6.0 expected all worldfile state variables to be included and organized in a required order. RHESSys version 6 (rhessys6.0) can include all – but only requires -specific worldfile state variables be included and organized in a required order, while inclusion of all other state variables is optional and these will only be recognized by precise name (read by their exact tag) rather than the order in which they appear.    
 
In versions prior to 6.0, the name of the worldfile state variable was irrelevant to the RHESSys program, and was only included so a user could identify what the value for a given line corresponded to. For example, RHESSys applied the value on the 11th line under the patch level to the variable root zone storage in the code, regardless of whether the state variable value was labeled as rz_storage, rootzone_store or some other version of the name, or even mislabeled as a totally different state variable.
 
In this new version, the worldfile is read in a mixed approach. The established hierarchical structure remains unchanged (_world, _basin, _hillslope, _zone, _patch, _canopy_strata), and particular state variables within each section must be included and occur in a mandatory order (these are the required variables). All other state variables within each section are discretionary, and will be recognized by exact name rather than the order in which they appear (optional variables). However, optional state variables that are included must still be associated with the appropriate level of the hierarchical structure (i.e. soil state variables must still be included under the _patch level and vegetation variables under the _canopy_strata level), although the order of ‘optional’ state variables within a section is not mandatory – BUT, when included, they must be placed within the level as they would normally appear (i.e. within the _patch level, if including the optional state variables litter.cover_fraction and litter.rain_stored – they must be placed after required state variable slope and before required state variable n_basestations, but it would not matter what order the optional state variables themselves occured in). (see table below for ‘normal’ placement)

Eliminating a fixed order for all worldfile state variables and instead recognizing state variables by name - allows developers to add in new state variables as additional functionality is integrated with RHESSys code. Also, this effectively makes state variables recognized by exact name ‘optional’ – so if not included - RHESSys will use the default value in the code for the excluded/missing state variable. This can help to reduce the size of worldfiles, particularly redefine worldfiles, as well as initial worldfiles. 

For those state variables recognized only by name, the name must now be accurate to match the expected name within the code. RHESSys will not recognize ‘optional’ state variables with inaccurate names, and excluded/missing or inaccurately named ‘optional’ state variables will automatically use the default value assigned in the code. For some of the required/ordered state variables, the name has been changed slightly to make it more descriptive and unique to the associated spatial level. 

Note: there is one level name required name change: the _stratum hierarchal level is now called _canopy_strata.

The template to create a worldfile can now consist of just the header, each of the spatial hierarchy levels, and those state variables required for each level (see table below). An ‘optional’ state variable must only be included if a value other than the default value is desired for that variable. However, new worldfiles resulting from an output_current_state [TEC](https://github.com/RHESSys/RHESSys/wiki/Temporal-Event-Control-File-%28TEC-file%29) event will automatically print out/include all possible state variables, required and optional.

See the table below for state variables that are required or optional in a worldfile, the accurate names, and the default values for optional state variables. 

RHESSys version 6.0 is not backward compatible with worldfiles created with RHESSys 5.X and earlier due to incompatible state variable names. Therefore, older worldfile state variable names must be ‘corrected’ for compatibility with the new version. This can be done either by:     
1) running a short simulation with rhessys5.20 and outputting a corrected worldfile, or 
2) applying an AWK script to older worldfiles

### Transform Worldfile    
#### Transform a worldfile created from an earlier version to be compatible with rhessys6.0 by running a short simulation    
A short simulation can be used to output a new worldfile with the correct state variable names for use with RHESSys 6. Run a simulation with the rhessys5.20 version using the ‘old’ worldfile as input, and include an output_current_state event in the [TECfile](https://github.com/RHESSys/RHESSys/wiki/Temporal-Event-Control-File-%28TEC-file%29) to output a new worldfile with the updated state variable names. This can be a short simulation so that the run will have very limited effects on the state variable values (just 2 days of processing). For example: 
1)	day 1 is the start date of the simulation (i.e. –st 2009 10 1 1 on RHESSys command line), 
2)	the TEC event occurs on day 2 (i.e. 2009 10 2 1 output_current_state in the tecfile),
3)	day 3 is the end date of the simulation (i.e. –ed 2009 10 3 1 on RHESSys command line
4)	The new output worldfile will have the same name as the input worldfile, with a date extension appended to it. For example, if the input worldfile name were world.watershed, using the above short run example, the output worldfile name would be world.watershed.Y2009M10D2H1. 
5)	Change the worldfile name to something meaningful (i.e. remove the date extension) and it should now be ready for use with the new RHESSys 6 version.

#### Transform a worldfile from an earlier version to the new version with an AWK script
Apply the AWK script transform_world_names.awk to the ‘old’ worldfile to correct the state variable names for use with the new RHESSys 6 version, without affecting state variable values.    
The awk script is included with the code download under the util directory (i.e. rhessys_git/util)     
Execute as follows:    

```Shell
Format:
U> awk -f name_of_script.awk < worldfile_to_change > new_worldfile_written_out_with_changes
Example:
U> awk –f transform_world_names.awk < world.watershed > world.newname
```    
                                                                                                       
Note: For this AWK script to work, the ‘old’ state variable names listed in the AWK script must match the names in your ‘old’ worldfile – the worldfile you are trying to change (i.e. world.watershed in the example above). For example, this line in the transform_world_names.awk script:    

```Shell
U>($2 == "east_horizon") {printf("%f      %s\n",$1,$2="e_horizon"); a=1;}
```                                         

tells the program to search the worldfile you are making a change to for the text in the first instance of the AWK script,  i.e. “east_horizon” - and alter it in the new worldfile that will be created to match the text in the second instance of the AWK script, i.e. “e_horizon”. Therefore, for this AWK script to work - the state variable in the worldfile you are changing must match the first instance, i.e. east_horizon – if it is something else, i.e. e_horz – then edit the AWK script accordingly.
 
In most cases, the names in the AWK script will match the names of existing worldfiles – as they were taken from standard ‘old’ state variable names. In some cases a few state variable names have fluctuated from worldfile to worldfile, i.e. the ‘old’ name may be soil_default or it may be soil_default_ID, landuse_default or landuse_default_ID. This AWK script accounts for both of those possibilities. However, if you made any changes to the state variable names for some reason, you will need to change the name in the AWK file accordingly.     

### Worldfile contents    
RHESSys 6.0 and above required and optional state variable names, default values, template body format (header must still be included at beginning of template). Use scroll bar beneath table to see last column.    
 
|Level|State Variable Name|Necessity|User Defined|Default Value|Units|
|-------|-----------------|---------|------------|-------------|-------|
|_world |		  |Required |	map      |	       |integer|
|_basin |		  |Required |	map      |	       |integer|    
|       |	X	  |Optional |	         |    0      |meters|        
|       |       y       |Optional |          |    0      |meters|
|       |	z	  |Required |	map	 |             |meters |
|	|basin_parm_ID	  |Required |	value/map|	       |integer|
|	|latitude	  |Required |	number	 |	       |decimal degrees|
|	|n_basestations	  |Required |	number	 |	       |Integer|
|_hillslope|		  |Required |	map	 |	       |integer|
|	|x|	Optional|		|0|	meters|
|	|y|	Optional|		|0|	meters|
|	|z|	Required|	map||		meters|
|	|hill_parm_ID|	Required|	value/map||		integer|
|	|gw.storage|    Optional|		|0|	meter|
|	|gw.NO3|	Optional|		|0|	meters|
|	|n_basestations|	Required|	number||integer|
|_zone|		|Required|	map||		integer|
|	|x|	Optional|		|0|	meters|
|	|y|	Optional|		|0|	meters|
|	|z|	Required|	map||		meters|
|	|zone_parm_ID|	Required|	value/map||		integer|
|	|area|	Required|	use ‘area’||		meters2|
|	|slope|	Required|	map||		degrees|
|	|aspect|	Required|	map map||		degrees|
|	|precip_lapse_rate|	Optional|		|1|	meters/meters|
|	|e_horizon|	Required|	value/map||		unitless|
|	|w_horizon|	Required|	value/map||		unitless|
|	|n_basestations|	Required|	number||		integer|
|	|zone_base_station_ID|	Required|	value/map||		integer|
|_patch	|	             |Required|	map||		integer|
|	|x|	Optional|		|0|	meters|
|	|y|	Optional|		|0|	meters|
|	|z|	Required|	map||		meters|
|	|soil_parm_ID|	Required|	value/map||		integer|
|	|landuse_parm_ID|	Required|	value/map||		integer|
|       |fire_parm_ID|Optional| | | |[about](https://github.com/RHESSys/RHESSys/wiki/WMFire:-Running-RHESSys-with-Fire-Spread-&-Fire-Effects) |
|	|area|	Required|	use ‘area’||		meters2|
|	|slope|	Required|	map||		degrees|
|	|lna|	Optional|		|7|	unitless|
|	|Ksat_vertical|	Optional|		|1|	unitless|
|	|mpar|	Optional|		|0|	unitless|
|	|rz_storage|	Optional|		|0|	meters|
|	|unsat_storage|	Optional|		|0|	meters|
|	|sat_deficit|	Optional|		|1|	meters|
|	|snowpack.water_equivalent_depth|	Optional|		|0|	meters|
|	|snowpack.water_depth|	Optional|		|0|	meters|
|	|snowpack.T|	Optional|		|0|	degrees|
|	|snowpack.surface_age|	Optional|		|0|	days|
|	|snowpack.energy_deficit|	Optional|		|0|	degrees|
|	|litter.cover_fraction|	Optional|		|1|	percent 0-1|
|	|litter.rain_stored|	Optional|		|0|	meters|
|	|litter_cs.litr1c|	Optional|		|0.031|	kg C m2|
|	|litter_ns.litr1n|	Optional|		|0.00093|kg N m2|
|	|litter_cs.litr2c|	Optional|		|0|	kg C m2|
|	|litter_cs.litr3c|	Optional|		|0|	kg C m2|
|	|litter_cs.litr4c|	Optional|		|0|	kg C m2|
|	|soil_cs.soil1c|	Optional|		|0|	kg C m2|
|	|soil_ns.sminn|	Optional|		|0|	kg N m2|
|	|soil_ns.nitrate|	Optional|		|0|	kg N m2|
|	|soil_cs.soil2c|	Optional|		|0|	kg C m2|
|	|soil_cs.soil3c|	Optional|		|0|	kg C m2|
|	|soil_cs.soil4c|	Optional|		|0|	kg C m2|
|	|n_basestations|	Required|	number	||	integer|
|_canopy_strata|		|Required|	map	||	integer|
|	|veg_parm_ID|	Required|	value/map	||	integer|
|	|cover_fraction|	Optional|		|1|	% 0-1|
|	|gap_fraction|	Optional	|	|0|	% 0-1|
|	|rootzone.depth|	Required|	value/map||	meters|
|       |cs.stem_density| Optional      |       |0.02| |
|	|snow_stored|	Optional	|	|0|	meters|
|	|rain_stored|	Optional	|	|0|	meters|
|	|cs.cpool|	Optional	|	|0|	kg C m2|
|	|cs.leafc|	Optional	|	|0|	kg C m2|
|	|cs.dead_leafc|	Optional	|	|0|	kg C m2|
|	|cs.leafc_store|	Optional|	|0|	kg C m2|
|	|cs.leafc_transfer|	Optional|	|0|	kg C m2|
|	|cs.live_stemc|	Optional	|	|0|	kg C m2|
|	|cs.livestemc_store|	Optional|	|0|	kg C m2|
|	|cs.livestemc_transfer|	Optional|	|0|	kg C m2|
|	|cs.dead_stemc|	Optional	|	|0|	kg C m2|
|	|cs.deadstemc_store|	Optional|	|0|	kg C m2|
|	|cs.deadstemc_transfer|	Optional|	|0|	kg C m2|
|	|cs.live_crootc|	Optional|	|0|	kg C m2|
|	|cs.livecrootc_store|	Optional|	|0|	kg C m2|
|	|cs.livecrootc_transfer|Optional|	|0|	kg C m2|
|	|cs.dead_crootc|	Optional|	|0|	kg C m2|
|	|cs.deadcrootc_store|	Optional|	|0|	kg C m2|
|	|cs.deadcrootc_transfer|Optional|	|0|	kg C m2|
|	|cs.frootc|	Optional|		|0|	kg C m2|
|	|cs.frootc_store|	Optional|	|0|	kg C m2|
|	|cs.frootc_transfer|	Optional|	|0|	kg C m2|
|	|cs.cwdc|	Optional	|	|0|	kg C m2|
|	|epv.prev_leafcalloc|	Optional|	|0|	kg C m2|
|	|ns.npool|	Optional	|	|0|	kg N m2|
|	|ns.leafn|	Optional	|	|0|	kg N m2|
|	|ns.dead_leafn|	Optional	|	|0|	kg N m2|
|	|ns.leafn_store|	Optional|	|0|	kg N m2|
|	|ns.leafn_transfer|	Optional|	|0|	kg N m2|
|	|ns.live_stemn|	Optional	|	|0|	kg N m2|
|	|ns.livestemn_store|	Optional|	|0|	kg N m2|
|	|ns.livestemn_transfer|	Optional|	|0|	kg N m2|
|	|ns.dead_stemn|	Optional	|	|0|	kg N m2|
|	|ns.deadstemn_store|	Optional|	|0|	kg N m2|
|	|ns.deadstemn_transfer|	Optional|	|0|	kg N m2|
|	|ns.live_crootn|	Optional|	|0|	kg N m2|
|	|ns.livecrootn_store|	Optional|	|0|	kg N m2|
|	|ns.livecrootn_transfer|Optional|	|0|	kg N m2|
|	|ns.dead_crootn|	Optional|	|0|	kg N m2|
|	|ns.deadcrootn_store|	Optional|	|0|	kg N m2|
|	|ns.deadcrootn_transfer|Optional|	|0|	kg N m2|
|	|ns.frootn|	Optional|		|0|	kg N m2|
|	|ns.frootn_store|	Optional|	|0|	kg N m2|
|	|ns.frootn_transfer|	Optional|	|0|	kg N m2|
|	|ns.cwdn|	Optional	|	|0|	kg N m2|
|	|ns.retransn|	Optional	|	|0|	kg N m2|
|	|epv.wstress_days|	Optional|	|0|	
|	|epv.max_fparabs|	Optional|	|0|	
|	|epv.min_vwc|	Optional	|	|0|	
|	|n_basestations|	Required|	number||integer|


### Redefine
#### Redefine world events with new RHESSys version 6.0 and above    
With RHESSys version 6.0 and above, the template used to redefine the composition of a worldfile (i.e. reduce C & N stores, change the vegetation type, include development, etc…) can now just include each of the required hierarchal levels (_world, _basin, _hillslope, _zone, _patch, _canopy_strata), the required state variables, and only those optional state variable(s) where you want a change to occur. 

For example, if you simply want to change the vegetation cover fraction of each spatial unit in the watershed, you would only need to include level names, required state variables, and only the cover_fraction optional state variable with the new value - and all other optional state variables can be excluded (make sure to place optional state variables among required variables as they would normally occur: cover_fraction must be placed after required state variable veg_parm_ID and before required state variable rootzone.depth). (see example below)

This will greatly reduce the size of the redefine worldfile created from the redefine template, as only the required state variables and the state variable being changed will be included for each unit across the landscape. In the case where you may have many redefine world events during a simulation (i.e. perhaps you are introducing additional development over time, or assimilating data from another source like remote sensing, which would require multiple redefine worldfiles), this will minimize the size of the multiple redefine worldfiles. This can be very important when working on large watersheds, where large worldfiles can consume hard drive space.

If no change is being applied to the required state variables, give them a value of -9999 to keep the original value. List the new value (or map of values) for the optional state variables where a change is to occur.

Example: If you wanted to reduce C&N vegetation stores, as in the case of fire/clearing, then you would include each of the _canopy_strata C&N state variables with a new value or map of values (place after required state variable rootzone.depth and before required state variable n_basestations). However, you would not need to include optional state variables from any of the other hierarchal levels, and the order of the optional state variables would not matter.


#### Generate redefine worldfile    
Generate the redefine worldfile with the RHESSysPreprocessing R package [world_redefine](https://github.com/RHESSys/RHESSysPreprocessing/blob/master/R/world_redefine.R) function.    

You will need to give the world_redefine function the following inputs:    
**template** = File used to generate redefine worldfile for RHESSys    
**name** = Name and path of redefine worldfile to be created - redefine worldfiles must be have the same name as the existing worldfile to be redefined, appended by the date of the redefine (in RHESSys date format Year Month Day Hour), i.e. if your worldfile to be redefined is named example.world and the date of redefinition is Aug. 15 2009, then the redefinition worldfile name must be example.world.Y2009M8D15H1        
**type** = Input file type to be used, default is raster. Type "Raster" will use rasters in GeoTiff or equivalent format (see Raster package), and file names must match those indicated in the template (i.e. if your raster is named coverfract.tif, then you must use the name coverfract.tif in the template - the name in the template must contain the .tif extension).    
ASCII is supported, but 0's cannot be used as values for data.    
**typepars** = If using **type** 'raster', **typepars** should be a string indicating the path to a folder containing the raster files that are referenced by the template.    
**overwrite** = Overwrite an existing redefine worldfile if it exists. FALSE is default and prompts a menu if worldfile already exists.    

Example input to world_redefine function:    
template = "worldfiles/templates/template.redef"    
name = "worldfiles/example.world.Y2009M8D15H1"    
type = "raster"    
typepars = "spatial" (i.e. spatial is the directory where the raster is)    
overwrite = TRUE or FALSE    

Then run the world_redefine function.    

```(Old method, no longer supported as of rhessys6.0 - The process of generating a redefine worldfile remains unchanged - run Grass To World (g2w) and include the No Header (-nh) option. The required naming format of the redefine worldfile remains the same – it must be the name of the worldfile you are redefining appended by the date the redefine is to occur, in standard RHESSys date format (Year Month Day Hour).)```
```For example, if your worldfile is called world.watershed, and you want the redefine event to occur on 8/15/2009 - then to create the redefine worldfile from the redefine template, in GRASS run the command:    G> g2w –nh –t template.redef –w world.watershed.Y2009M8D15H1```    


[Application](https://github.com/RHESSys/RHESSys/wiki/Redefining-the-worldfile#apply-the-redefinition-worldfile) of the redefine event remains unchanged – include a redefine TEC event in the [TECfile](https://github.com/RHESSys/RHESSys/wiki/Temporal-Event-Control-File-%28TEC-file%29) with the date matching the date appended to the redefine worldfile, i.e. in the tecfile include:

    2009 8 15 1 redefine_world

### Redefine Template
#### Redefine template format for rhessys6.0 and above – Minimum required

|Level|	State Variable Name|	User Defined|	If no change desired|	Units|
|-----|--------------------|----------------------------------|---------------------|--------|
|_world|	|map|	-9999|	integer|
|_basin	|	|map|-9999|	integer|
|	|z	|map|	-9999|	meters|
|	|basin_parm_ID|	value/map|	-9999|	integer|
|	|latitude|	number|	-9999|	decimal degrees|
|	|n_basestations|	number|	-9999|	Integer|
|_hillslope|		|map|	-9999|	integer|
|	|z|	map|	-9999|	meters|
|	|hill_parm_ID|	value/map|	-9999|	integer|
|	|n_basestations|	number|	-9999|	integer|
|_zone	|	|map|	-9999|	integer|
|	|z	|map|	-9999|	meters|
|	|zone_parm_ID|	value/map|	-9999|	integer|
|	|area|	use ‘area’|	-9999|	meters2|
|	|slope|	map|	-9999|	degrees|
|	|aspect|	map map|	-9999|	degrees|
|	|e_horizon|	value/map|	-9999|	unitless|
|	|w_horizon|	value/map|	-9999|	unitless|
|	|n_basestations|	number|	-9999|	integer|
|	|zone_base_station_ID|	value/map|	-9999|	integer|
|_patch|		|map|	-9999|	integer|
|	|z|	map|	-9999|	meters|
|	|soil_parm_ID|	value/map|	-9999|	integer|
|	|landuse_parm_ID|	value/map|	-9999|	integer|
|	|area|	use ‘area’|	-9999|	meters2|
|	|slope|	map|	-9999|	degrees|
||	n_basestations|	number|	-9999|	integer|
|_canopy_strata|		|map|	-9999|	integer|
||	veg_parm_ID|	value/map|	-9999|	integer|
||	rootzone.depth|	value/map|	-9999|	meters|
||	n_basestations|	number|	-9999|	integer|

#### Example Redefine Template Structure: redefine of state variable cover_fraction    

|Level|Required State Variable|Variables with no change|Variables to change|    
|-----|-----------------------|------------------------|-------------------|
|_world|	Map Name|||		
|_basin|	Map Name|||		
||z|		-9999||	
||basin_parm_ID|		-9999||	
||latitude|		-9999	||
||n_basestations|		-9999||	
|_hillslope|	Map Name|||		
||z|		-9999||	
||hill_parm_ID|		-9999||	
||n_basestations|		-9999||	
|_zone|	Map Name|||		
||z|		-9999||	
||zone_parm_ID|		-9999||	
||area|		-9999||	
||slope|		-9999||	
||aspect|		-9999||	
||e_horizon|		-9999||	
||w_horizon|		-9999||	
||n_basestations|		-9999||	
||zone_base_station_ID|		-9999||	
|_patch|	Map Name|||		
||z|		-9999||	
||soil_parm_ID|		-9999||	
||landuse_parm_ID|		-9999||	
||area|		-9999||	
||slope|		-9999||	
||n_basestations|		-9999||	
|_canopy_strata|map name|||			
||veg_parm_ID|		-9999||	
||_**cover_fraction**_|			|0.5|
||rootzone.depth|		-9999||	
||n_basestations|		-9999||	
 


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


