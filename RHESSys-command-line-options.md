

#### Example RHESSys command line structure:    
(the example command line below is set up following the standard RHESSys directory structure, i.e. command line to be run in a terminal window from within the _scripts_ directory - so it is looking for input files in their associated directories - back one directory relative to where the command is being run from, i.e.    
if running this command line from within the _scripts_ directory, RHESSys will look back one directory (..) then into the _worldfiles_ directory to find the file _world.name_)    

>rhessys5.19  -t _../tecfiles/tec.name_  -w _../worldfiles/world.name_  -whdr _../worldfiles/world.name.hdr_    
>-r _../flowtables/flow.name_ -st _year month day hour_ -ed _year month day hour_  -pre _../out/prefix_name_    
>-s _# #_ -sv _# #_ -svalt _# #_ -gw _# #_ -b -g    
  
For Example    
    
    rhessys5.19  -t ../tecfiles/tec.spinup  -w ../worldfiles/world.hja.30m  -whdr ../worldfiles/world.hja.hdr  -r ../flowtables/flow.hja.30m  -st 1960 10 1 1  -ed 2015 10 1 1  -pre ../out/hja.30m.su55yr  -s 1.2 204  -sv 1.2 204  -svalt .84 1.8  -gw .14 .62  -b  -g      

## Command line options and format:    

**-w** _Name of the worldfile (and path to the file)_ **(REQUIRED)**     

**-whdr** _Name of the worldfile header_ _(and path to the file)_ (must use the .hdr extension on file name)     
**(Only required if prefix name is different from worldfile name, i.e. world.example & world.example.hdr = -whdr does not have to be included; world.example & world.something.hdr = must include -whdr with the name of the worldfile header file)**    
   
**-t** _Name of the tecfile (and path to the file)_ **(REQUIRED)**     
  
**-r** _Name of the flowtable (and path to the file)_    
(Necessary for explicit routing (if "-r" is not used then TOPMODEL routing will be used by default)    

**-b**    
Necessary for basin output

>Note: for hillslope, zone, patch, and stratum output - either all units or just a single selected unit can be output to the results file, i.e. you can either output all patches or just one patch (at this time, you can not output multiple selected units - you can output all or just one)    
>To output a select unit (i.e. a single hillslope or a single patch), give the full 'address' to the unit with regard to the hierarchal containment structure: _basin, hillslope, zone, patch, canopy_stratum_.    
>So - you would list the ID for each hierarchal unit in which your selected unit is contained, i.e.    
>if you want output for a particular patch, you would need to first give the basinID, hillslopeID, and zoneID in which that patchID is located. If the patchID is 1234, and it resides in zoneID 123, which resides in hillslope 12, which resides in basinID 1, then the command line syntax would be:    
>-p 1 12 123 1234    

Please read [Output design](https://github.com/RHESSys/RHESSys/wiki/RHESSys-output#output-design) before choosing to output all of a spatial unit over a long period of time (i.e. before you choose to print output for all patches over 20 years, please read!
  
**-h** (_optional: basinID,  hillslopeID)_        
Necessary for hillslope output; the ID is used to specify an individual hillslope, no ID implies all hillslopes  
  
**-z** (_optional: basinID, hillslopeID, zoneID)_    
Necessary for zone output; the ID is used to specify individual zones, no ID implies all zones  
  
**-p** (_optional: basinID, hillslopeID, zoneID, patchID)_    
Necessary for patch output; the ID is used to specify individual patches, no ID implies all patches    
    
**-c** (_optional: basinID, hillslopeID, zoneID, patchID, stratumID)_        
Necessary for canopy stratum output; the ID is used to specify individual strata, no ID implies all strata  
  
**-g**     
specifies dynamic version of RHESSys, if "-g" not used, then RHESSys defaults to static mode.    

**-s** _value value <optional value>_	  
Sensitivity parameters (-s must be followed by two parameter values for m and K, and a third optional value for soil depth, respectively). Values specify three multipliers which are used to scale specific variables initialized in the worldfile. The first required value designates m (senpar1), the decay of hydraulic conductivity with depth; the second required value designates K (senpar2), hydraulic conductivity at the surface; and the third optional value designates soil depth (senpar3). In the current implementation, the m, K, and soil depth parameter values initialized for all patches in the worldfile are multiplied by 1) senpar1 2) senpar2 and 3) senpar3 respectively during a simulation.    

**-sv** _value value_    
Sensitivity parameters (-sv must be followed by two values for m and K, respectively). Multipliers to scale the vertical decay of hydraulic conductivity with depth (m), and hydraulic conductivity at the surface (K). The values for -sv are often set to the same values as those used with -s above

**-svalt** _value value_    
Sensitivity parameters (-svalt must be followed by two values for po and pa, respectively). Multipliers to scale the pore size index (po) parameter and psi air entry parameters (pa) set in a soil definition file

**-gw** _value value_    
**(Recommend that gw1 not be used unless needed) **    
Sensitivity parameters (-gw must be followed by two values for gw1 and gw2, respectively) Specifies two multipliers which are used to scale specific variables. The first value is the multiplier of the sat_to_gw_coeff in the hillslope default file (representing the amount of water moving from the saturated store to the groundwater store). The second value is the multiplier of the gw_loss_coeff in the hillslope default file (representing the amount of water moving from the groundwater store to the stream).  
 

**-pre** _character string_    
Prefix to be used for output files   
 
**-st** _year month day hour_    
Start date (-st command line option must be followed by the simulation start date in the format: Year Month Day Hour); this overrides any start date used in older worldfiles  
  
**-ed** _year month day hour_    
End date (-ed command line option must be followed by the simulation end date in the format: Year Month Day Hour); this overrides any end date used in older worldfiles 
    
**-snowdistb** _value_    
If this command line flag is used RHESSys will run snow redistribution for each patch. To use this option the optional state variable  _snow_redist_scale_ must be added immediately after the state variable _snowpack.energy_deficit_ within the patch level in the worldfile. An optional tolerance parameter can be included with the command line to limit change in the water balance associated with snow redistribution. 
   
**-th** _value value_    
The first value is the threshold value for saturation deficit (it allows output of the number of days patch saturation falls below the threshold (water stress days), which can be used an annual water stress index). The second value is the threshold value for streamflow (it allows output of the number of low flow days below some set threshold). The -th option is meant to be used with yearly output - which requires the print_yearly_on event in the tecfile.
    
**-tmp** _value_     
Sensitivity analysis of soil N decay rate 
   
**-dor** _value_     
Sets DON loss rate as a specified proportion of total mineralization, with DOC rate set using appropriate DON/DOC ratios (e.g. -dor 0.03 sets the DON loss rate as 3% of total mineralization)   
 
**-old**     
Read a worldfile from the previous version of RHESSys and set any new world state variables to defaults (in this case Ksat_vertical to 1.0), note any world_state output will be a ver5.4 compatible worldfile 
   
**-vgsen** _value value value_     
Multipliers which alter vegetation specific parameters. The first value multiples specific leaf areas. The second value multiplies the ratio of shaded to sunlit leaf area. The third value is a multiplier used only with the Dickenson algorithm of carbon allocation (set at the epc.allocation_flag variable in the vegetation definition file). It changes the allocation of net photosynthate sensitivity based on the current LAI. If not using the Dickenson strategy of carbon allocation (i.e. using Waring or default Constant strategies), set third value to 1.0. (i.e. -vgsen 1.0 2.0 1.0)    

**-csv**    
Produce comma delimited output (this overrides previous use of output_csv_... in the tec file 
   
**-asciigrid** (Read in gridded climate data. For information on these files, see Gridded Climate Data)