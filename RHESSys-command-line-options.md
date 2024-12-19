1. [Anatomy of the RHESSys command line](#example-rhessys-command-line-structure)    
2. [Command line options](#command-line-options-and-format)
    * [File and temporal options](#file-and-temporal-options)
    * [Spatial level output options](#spatial-level-output-options)
    * [Sensitivity parameter options](#sensitivity-parameter-options)
    * [Additional options](#additional-options)    
3. [Using an Output Filter (instead of traditional standard output option)](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    


## Anatomy of the RHESSys command line
Example RHESSys command line structure & content:    
(the example command line below is set up following the standard RHESSys directory structure, i.e. command line to be run in a terminal window from within the _scripts_ directory - so it is looking for input files in their associated directories - back one directory relative to where the command is being run from, i.e.    
if running this command line from within the _scripts_ directory, RHESSys will look back one directory (..) then into the _worldfiles_ directory to find the file _world.name_)    

>rhessys.version_number  -t _../tecfiles/tecfile_name_  -w _../worldfiles/worldfile_name_  -whdr ../worldfiles/worldfile _header_name.hdr_     
-r _../flowtables/flowtable_name_ -st _year month day hour_ -ed _year month day hour_  -pre _../out/prefix_name_    
-s _# #_ -sv _# #_ -svalt _# #_ -gw _# #_ -b -g    
  
For Example    
    
>rhessys6.0  **-t** ../tecfiles/tec.spinup  **-w** ../worldfiles/world.hja.30m **-whdr** ../worldfiles/world.hja.hdr  
**-r** ../flowtables/flow.hja.30m  **-st** 1960 10 1 1  **-ed** 2015 10 1 1  **-pre** ../out/hja.30m    
**-s** 1.2 204  **-sv** 1.2 204  **-svalt** .84 1.8 **-gw** .14 .62  -b  -g      

## Command line options and format:
### File and temporal options
|Command|Input|Info|
|------|-----|----|
-w|Name of the [worldfile](https://github.com/RHESSys/RHESSys/wiki/Worldfile) _(and path to the file)_|<strong>REQUIRED</strong>     
-whdr| Name of the worldfile header with the .hdr extension on file name _(and path to the file)_|Only required if **prefix** name of header file is different from worldfile name, i.e. <br />• example.world & example.world.hdr: -whdr does not have to be included <br />• example.world & different_name.hdr: **must** include -whdr with the name of the input worldfile header file    
-par| integer > 0 <br>syntax: "-par 1",<br>"-par 25", "-par 12345"|used for parallel output state of the world creation; appends the integer to the output worldfile name [(additional information/example usage)](https://github.com/RHESSys/RHESSys/wiki/Additional-command-line-options#rhessys-command-line-option-par)
-redefn|Prefix of a redefine worldfile|Only used IF the **prefix** of the redefine world is different from the worldfile name being used in the simulation ([(format/usage information)](https://github.com/RHESSys/RHESSys/wiki/Additional-command-line-options#rhessys-command-line-option-redefn)    
-t|Name of the [tecfile](https://github.com/RHESSys/RHESSys/wiki/Temporal-Event-Control-File-%28TEC-file%29) (and path to the file)|<strong>REQUIRED</strong>     
-r|Name of the flowtable (and path to the file)|Necessary for explicit routing (if "-r" is not used then TOPMODEL routing will be used by default
-st|Start Date in the format: year month day hour|<strong>REQUIRED</strong> (example: -st 2005 10 1 1)  
-ed|End Date in the format : year month day hour|<strong>REQUIRED</strong> (example: -ed 2015 10 1 1)
-pre|character string - name for output|Prefix to be used for output files (example: _-pre hja.30m_ produces the output files hja.30m_basin.daily, hja.30m_basin.monthly, etc...) 

### Spatial level output options    
>Note: for hillslope, zone, patch, and stratum output - either all units or just a single selected unit can be output to the results file, i.e. you can either output all patches or just one patch (at this time, you can not output multiple selected units - you can output all or just one)    
>To output a select unit (i.e. a single hillslope or a single patch), give the full 'address' to the unit with regard to the hierarchal containment structure: _basin, hillslope, zone, patch, canopy_stratum_.    
>So - you would list the ID for each hierarchal unit in which your selected unit is contained, i.e.    
>if you want output for a particular patch, you would need to first give the basinID, hillslopeID, and zoneID in which that patchID is located. If the patchID is 1234, and it resides in zoneID 123, which resides in hillslope 12, which resides in basinID 1, then the command line syntax would be:    
>-p 1 12 123 1234    

>Please read [Output design](https://github.com/RHESSys/RHESSys/wiki/RHESSys-output#output-design) before choosing to output all units in spatial level over a long period of time (i.e. before you choose to print output for all patches over 20 years, please read!    
    
|Command|Use|Optional|
|------|----|--------|
-b|Necessary for basin output|
-g|Necessary for growth output|specifies "grow" version of RHESSys, which allows growth & mortality of vegetation; if "-g" is not used, then RHESSys defaults to a constant mode, vegetation will remain 'fixed' as initialized, allowing only seasonal fluctuation and no mortality   
-h|Necessary for hillslope output|_basin_ID  hillslope_ID_; the ID is used to specify output for an individual hillslope, no ID's after -h implies print output for all hillslopes  
-z|Necessary for zone output|_basin_ID hillslope_ID zone_ID_; the ID is used to specify output for an individual zone, no ID's after -z implies print output for all zones    
-p|Necessary for patch output|_basin_ID hillslope_ID zone_ID patch_ID_; the ID is used to specify output for an individual patch, no ID's after -p implies all patches    
-c|Necessary for canopy stratum output|_basin_ID hillslope_ID zone_ID patch_ID stratum_ID_; the ID is used to specify individual strata, no ID implies all strata  
### Sensitivity parameter options
|Option|Input|Info|
|------|-----|----| 
-s|value value optional_value (ie. -s 1 100)|_-s_ must be followed by two parameter values for _m_ and _K_ (and a third _optional_ value for soil depth can be included, but is rarely used) respectively. Values specify three multipliers which are used to scale specific variables initialized in the definition files. The first _required_ value designates _m_, the decay of hydraulic conductivity with depth -  and this is a multiplier on the value set for the _m_ parameter in the soil definition files; the second _required_ value designates _K_, hydraulic conductivity at the surface - and is a multiplier on the value set for _Ksat_0_ in the soil definition files; and the third **_optional_** value designates _soil depth_ - and is a multiplier on the _soil_depth_ parameter in the soil definition files . In the current implementation of RHESSys - the m, K, and soil depth parameter value initialized for each patch in the worldfile are multiplied by 1) senpar1 2) senpar2 and 3) senpar3 respectively during a simulation.    
-sv|value value|_-sv_ must be followed by two values for _m_ and _K_, respectively. These are multipliers to scale the _vertical_ decay of hydraulic conductivity with depth (m), and _vertical_ hydraulic conductivity at the surface (K). The values for -sv are often set to the same values as those used with -s above.
-svalt|value value|_-svalt_ must be followed by two values: 1 for _pa_ and 1 for _po_, respectively, in that order. These are multipliers to scale the psi_air_entry (pa) & pore_size_index (po) values that are set in the soil definition (default) parameter file.
-gw|value value|(Recommend that gw1 not be used unless needed) _-gw_ must be followed by two values for _gw1_ and _gw2_, respectively. Specifies two multipliers which are used to scale specific variables. The first value is a multiplier on the _sat_to_gw_coeff_ parameter set in the soil definition file (representing the amount of water moving from the saturated store to the groundwater store). The second value is a multiplier on the _gw_loss_coeff_ parameter in the hillslope default file (representing the amount of water moving from the groundwater store to the stream).
-vgsen|value value value|Multipliers which alter vegetation specific parameters. The first value multiples specific leaf areas. The second value multiplies the ratio of shaded to sunlit leaf area. The third value is a multiplier used only with the Dickenson algorithm of carbon allocation (set with the epc.allocation_flag variable in the vegetation definition file). It changes the allocation of net photosynthate sensitivity based on the current LAI. If not using the Dickenson strategy of carbon allocation (i.e. using Waring or default Constant strategies), set third value to 1.0. (i.e. -vgsen 1.0 2.0 1.0)  
### Additional options

|Option &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;|Input|Info|
|----------------|----|--------|    
-climrepeat | no input is necessary following the argument | If this flag is set and simulation end date<br> goes beyond the end date of the climate input files,<br> RHESSys will repeat the sequence: RHESSys will find the next "day"<br> in the original climate sequence that is consecutive<br> in terms of month and day [(more information/example)](https://github.com/RHESSys/RHESSys/wiki/Information#additional-information-regarding-command-line-arguments)    
-snowdistb  |     value    |If this command line flag is used RHESSys<br> will run snow redistribution for each patch.<br> To use this option, the optional state variable<br>  _snow_redist_scale_ must be added immediately after<br> the state variable _snowpack.energy_deficit_ within<br> the patch level in the worldfile. An optional tolerance<br> parameter can be included with the command line to limit<br> change in the water balance associated with snow redistribution. 
-th|value value|The first value is the threshold value for saturation deficit (it allows<br> output of the number of days patch saturation falls below the threshold<br> (water stress days), which can be used an annual water stress index).<br> The second value is the threshold value for streamflow (it allows output<br> of the number of low flow days below some set threshold).<br> The -th option is meant to be used with yearly output - <br>which requires the print_yearly_on event in the tecfile.
-tmp|value|Sensitivity analysis of soil N decay rate 
-dor|value|Sets DON loss rate as a specified proportion of total mineralization,<br> with DOC rate set using appropriate DON/DOC ratios (e.g. -dor 0.03 sets the <br>DON loss rate as 3% of total mineralization)   
-old||Read a worldfile from a previous version of RHESSys and set<br> any new world state variables to defaults (in this case Ksat_vertical to 1.0), <br>note any world_state output will be a ver5.4 compatible worldfile 
-csv||Produce comma delimited output (this overrides previous use of output_csv_... in the tec file 
-asciigrid||Read in gridded climate data. For information on these files, see Gridded Climate Data)
-vmort_off||Turns carbon starvation mortality off