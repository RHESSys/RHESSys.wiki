# Output Filtering
1. [Output Filter Content](#construct-the-output-filter)     
    * [Filter Parts](#there-are-3-parts-to-a-filter)     
    * [Level and Variable composition](#level-and-variable-composition)    
        * [Sub-Level Output](#sublevel-output)    
        * [Sub-Routine Output](#subroutine-output)     
2. [Example Filters](https://github.com/RHESSys/RHESSys/tree/develop/util/OutputFilters)    
3. [List of Output Varialbes](https://github.com/RHESSys/RHESSys/wiki/Output-Filters)    
4. [Command Line](#rhessys-command-line-when-using-an-output-filter)


### Construct the Output Filter 
#### Rules
An output filter is a text file (object) which includes the output filter options.    
* More than one filter can be included in an output filter text file (i.e. Filter 1: Daily Basin output, Filter 2: Daily Patch output, Filter 3: Monthly Stratum output for just 3 particular stratum, etc...).    
* Each filter in the text file can only designate one [temporal level](#timestep) (timestep: Daily, Monthly, Yearly) and one [spatial level](#level) (basin, hillslope, zone, patch, stratum)
    * separate filters for Monthly Basin output, Daily Patch output, Yearly Stratum output, etc....    
    * to produce two different temporal outputs for the same spatial level, write a separate filter for each (i.e. separate filters for Daily Patch and Monthly Patch outputs)    
* Select variables are associated with each timestep and each spatial level. (Not all _Daily_ variables are available at a _Monthly_ or _Yearly_ timestep)    
* **Output Filters and TecFiles work together.** An Output Filter indicates **WHAT** to output (i.e. which variables, the temporal period they are associated, and the spatial level of interest) - but does not indicate **WHEN** for output to occur (i.e. the timing to start printing to the output file).
   * Continue to include the standard [[TecFile|Temporal Event Control File (TEC file)]] to include printing event dates.
   * The TecFile must include a temporal print event for each time period of output requested in the Output Filter, i.e. - if **daily basin output** as well as **monthly patch output** are requested in the Output Filters, then the TecFile must include a **_print_daily_on_** and a **_print_monthly_on_** event.    
* Each filter will produce a separate output file (i.e. five filters in a text file will produce five separate output files). Be sure to give each filter a unique output filename so they do not overwrite one another (or direct output to different directories).    
* Standard RHESSys output files (i.e. NAME_basin.daily, NAME_patch.daily) will not be produced when using an output filter - but the standard _.params_ files will continue to be generated.   
* The filter output files (the .csv or .netcdf files) will be named by the user supplied prefix (on the _filename_ line) designated in the **output filter file**  - while the standard _.params_ RHESSys output files will be named by the prefix designated on the RHESSys command line with the -pre option.    
* The “path” and “filename” elements need to be enclosed in double quotes.    
* Any defined state variable in the code can be output (at its associated level or aggregated to basin level) - however, not every state variable is available at every temporal level (i.e. there are variables that can only be output at a daily timestep, and others than can only be output at a monthly timestep).    
* Exact state variable names as defined in the code must be used for the filter variable names. However, name re-assignment is possible so that a user specified name is used in the output file instead of the actual code variable name (i.e. the state variable name that must be used in the filter for Stratum Gross Photosynthesis is cdf.psn_to_cpool - but the output filter allows that name to be reassigned to _gpsn_ for output purposes by using **gpsn=cdf.psn_to_cpool** in the filter variable list).   
* Patch and stratum level variables can be defined as arithmetic expressions (operators include: *, /, +, -, parentheses for groups, and negation). (Variables at basin level can only be named variables, not expression variables.) For example, to generate the output evapotranspiration (ET) in the output file, add the appropriate state variables together in the filter and re-assign to the name ET for the output file:   
**ET**=evaporation+evaporation_surf+exfiltration_sat_zone+exfiltration_unsat_zone+transpiration_unsat_zone+transpiration_sat_zone    
Other example output variables:    
**plantC**=cs.frootc+cs.leafc+cs.live_stemc+cs.dead_stemc+cs.live_crootc+cs.dead_crootc    
**streamflow_NO3**=streamflow_NO3+gw.NO3out    
**streamflow_DON**=streamflow_DON+gw.DONout    
**plant_resp**=cdf.total_mr+cdf.total_gr    
**canopy_store**=canopy_rain_stored+canopy_snow_stored   
**GPP**=cdf.psn_to_cpool    
**Biomass**=cs.totalc    
**NPP**=cdf.psn_to_cpool-cdf.total_mr-cdf.total_gr (subtract maintenance and growth from GPP)    
**stemc**=cs.live_stemc+cs.dead_stemc    
**AboveGroundBiomass**=cs.leafc+cs.live_stemc+cs.dead_stemc    


 

#### There are 3 parts to a filter:
1. **[timestep](#example)**:<a name="timestep"> specify daily or monthly, etc...
2. **output**:     
   a. **_format_**: specify the output format wanted (i.e. csv, netcdf),     
   b. **_path_**: specify the path where to write the output to (i.e. the _out_ directory),     
   c. **_filename_**: specify the prefix to give to the output filename (if _csv_ format with a filename prefix of _W8_basin_daily_ is designated, a file titled _W8_basin_daily.csv_ will be produced in the directory specified for path)    
3. **level**:<a name="level"> simply list the spatial level wanted: _basin_, _hillslope_, _zone_, _patch_, _stratum_ (don't write the word _level_ - just specify the name of the spatial level of output wanted)   
   a. **_ids_**: indicate what spatial ID's (ids) to output (if you are requesting basin output, the _ids:_ option would just be 1 since there is only 1 basin, if you want hill/patch/stratum output and you want ALL patches or stratum, _ids:_ would be 1 - BUT if you only wanted specific patches you would list the 'address' of those patches: the basinID, hillslopeID, zoneID, and patchID for each patch you want output for - so if you wanted output for patch 123 that lives in zone 123, that lives in hillslope 12, that lives in basin 1 - you would define the ids: options as: 1:12:123:123). Multiple ID's can be included (i.e. you can list 2 patches, 10 stratum, 5 hillslopes, etc...).    
   b. **_variables_**: list the variables you want to output    
Most processing inside RHESSys is done at the sub-levels to basin, i.e. in the patch or stratum levels.
To have output variables aggregated to basin level, variables must be designated by the spatial level the processing is done at followed by a dot (.) then the exact variable name. For example - streamflow is processed at the patch level, so if you want streamflow aggregated to basin level output - list basin for level, then the variable must be written as patch.streamflow. If requesting patch level streamflow output (rather than basin), then you just list the name of the variable and don't need the prefix (since streamflow is processed within that spatial level already).   

Example<a name="example"> output filter text file containing two filters, one for monthly basin output & one for daily stratum output for two specific stratum (note the basinID:hillslopeID:zoneID:patchID:stratumID are listed for 2 specific stratum):


    filter:     
      timestep: monthly    
      output:    
        format: csv    
        path: "../out"    
        filename: "XXX_basin"    
      basin:    
        ids: 1    
        variables: patch.streamflow, stratum.lai, hill.pcp     

    filter:     
          timestep: daily    
          output:    
            format: csv    
            path: "../out"    
            filename: "XXX_stratum"    
          stratum:    
            ids: 1:162:135119:135119:135119, 1:162:136790:136790:136790    
            variables: epv.height, epv.proj_lai 

This filter will produce two output files in csv format: XXX_basin.csv, XXX_stratum.csv.    
XXX_stratum.csv will contain height and lai for 2 stratum, ID 135119 & ID 136790.    


[Back to top](#output-filtering)

#### Level and Variable composition    
You need to know where your variables of choice are processed (or if the output you are eventually after is comprised of several variables that can be combined in the filter before output, i.e. evaporation+transporation=ET).  
When output is needed at a spatial level different than the level that variable is processed at - the processing level must be included as a prefix to that variable name. i.e. to get Basin level output for a Patch level processed variable:   

    processing_level_name.variable_name    

Some variables are subroutines of a variable - so 2 prefixes may need to be included:    

    processing_level_name.subroutine_name.variable_name     


##### SubLevel output
For example, _streamflow_ is processed at the **PATCH** level.    
To get **BASIN** level output for this **patch** level variable, include the sub-level name that the variable is processed at as a prefix to the variable name, i.e.     
for **Basin** level output of the **Patch** level variable **streamflow**, the _variable_ name to list when setting _level_=_basin_ is _patch.streamflow_    
If the variable is being output is at the level it is also processed at, then you just need to include the variable name, i.e.    
for patch level output of the patch level processed variable _streamflow_, the variable name to list when setting _level_=_patch_ is just list the variable name _streamflow_.   

##### SubRoutine output    
_nitrification_ (variable name sminn_to_nitrate) is a subroutine (called ndf) processed at the **PATCH** level:    
For **BASIN** level output, include the prefix of both the sub-level name it is processed at (patch) and the subroutine prefix of the processing level (ndf) = patch.ndf.sminn_to_nitrate    
For patch level output (the level this sub-routine is processed at), include just the subroutine prefix = ndf.sminn_to_nitrate    
(ndf is the abbreviation for the Nitrogen daily flux subroutine)    

Examples of filter text files can be seen [here](https://github.com/RHESSys/RHESSys/tree/master/util/OutputFilters).  

These state variables can be found listed [here](https://github.com/RHESSys/RHESSys/wiki/Output-Filters) and in rhessys/include/rhessys.h    

[Back to top](#output-filtering)

### RHESSys command line when using an output filter    
Include the -of command line option followed by the name of the output filter textfile to invoke the use of an output filter, i.e.:    
-of ../tecfiles/filter.yml    
Continue to include the standard tecfile as well to indicate the timing for output (i.e. when to start printing output).    
(The standard tecfile is also need to control other events as well, i.e. redefining the world).    
**DO NOT** include the command line option for spatial level of output, i.e. -b, -h, -z, -p, -c    
as the spatial level of output is now designated in the output filter.    
**DO** continue to include the growth command line output option (-g) if you want growth.       

[Back to top](#output-filtering)