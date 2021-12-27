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
An output filter is a text file which includes the output filter options.    

##### There are 3 parts to a filter:
1. **timestep**:  specify daily or monthly, etc...
2. **output**:     
   a. **_format_**: specify the output format you want (i.e. csv),     
   b. **_path_**: specify the path where to write the output to (i.e. the _out_ directory),     
   c. **_filename_**: specify the prefix you want to give to the output filename (so if you tell it you want _csv_ format with a filename prefix of _W8_basin_daily_, a file titled _W8_basin_daily.csv_ will be produced in the directory you specified)    
3. **level**: simply list the spatial level you want: _basin_, _hillslope_, _zone_, _patch_, _stratum_ (you don't write the word level - you just put the name of the spatial level you want   
   a. **_ids_**: indicate what spatial ID's (ids) to output (if you are requesting basin output, the _ids:_ option would just be 1 since there is only 1 basin, if you want hill/patch/stratum output and you want ALL patches or stratum, _ids:_ would be 1 - BUT if you only wanted specific patches you would list the 'address' of those patches: the basinID, hillslopeID, zoneID, and patchID for each patch you want output for - so if you wanted output for patch 123 that lives in zone 123, that lives in hillslope 12, that lives in basin 1 - you would define the ids: options as: 1:12:123:123)    
   b. **_variables_**: list the variables you want to output    
Most processing inside RHESSys is done at the sub-levels to basin, i.e. in the patch or stratum levels.
For output aggregated to basin level, give the spatial level the processing is done at followed by a dot (.) then the exact variable name. For example - streamflow is processed at the patch level, so if you want basin level streamflow (and you listed basin as the spatial level), then the variable must be written as patch.streamflow. If requesting spatial level patch output, (rather than basin) then you just list the name of the variable in patch and don't need the prefix.   

Example output filter text file containing two filters, one for monthly basin output & one for daily stratum output for two specific stratum (note the basinID:hillslopeID:zoneID:patchID:stratumID are listed for 2 specific stratum):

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

This filter will produce two output files in csv format: XXX_basin.csv, XXX_stratum.csv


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
On the command line include the -of option followed by the name of the filter textfile, i.e.:    
-of tecfiles/filter.yml    
continue to include the standard tecfile as well to indicate the date & type of output.    
**DO NOT** include the command line option for spatial level of output, i.e. -b, -h, -z, -p, -c    
as the spatial level of output is now designated in the output filter.    
**DO** continue to include the growth command line output option (-g) if you want growth.       

[Back to top](#output-filtering)