## Basin OUTPUT FILTER variables     
(for output filter _level_ name basin)    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    

Basin level output represents an aggregated summary of variables from the lower spatial hierarchy levels. Aggregated values (e.g., sums or averages) from all lower levels are scaled by area.    
    
All state variables from each of the sub-levels (hillslope, zone, patch, canopy strata) are available aggregated to the basin area with an _OUTPUT FILTER_: when **-of OutputFilterFileName.yml** is used on the command line.    

    ℹ️ Output Filters give the user more control and more options over desired output. An Output Filter can output any and/or select state 
    variable (compared to the limited number of predetermined basin output variables that are generated with the legacy/STANDARD -b command 
    line option).    
    Only **one** command line output option style can be used to generate output from a RHESSys run - either:    
    1. Output Filter (-of command line option) (RECOMMENDED)     
    OR    
    2. legacy/_Standard_ (-b, -h, -z, -p, -c command line options)    


* Not every state variable is available at every temporal level, i.e. there are variables that can only be output at a daily timestep, and selected variables available at a monthly or yearly timestep.     
    * All **daily** sub-level variables can be aggregated to Basin level at a daily timestep    
    * Only variables that are available for a sub-level at a monthly timestep can also be output for Basin level at a monthly timestep    
    * Only variables that are available for a sub-level at a yearly timestep can also be output for Basin level at a yearly timestep    
        * [Hillslope](https://github.com/RHESSys/RHESSys/wiki/Hillslope-Output-Variables)    
            * [Yearly](https://github.com/RHESSys/RHESSys/wiki/Hillslope-Output-Variables#yearly-hillslope-output)    
            * [Monthly](https://github.com/RHESSys/RHESSys/wiki/Hillslope-Output-Variables#monthly-hillslope-output)    
            * [Daily](https://github.com/RHESSys/RHESSys/wiki/Hillslope-Output-Variables#daily-hillslope-output)    
        * [Zone](https://github.com/RHESSys/RHESSys/wiki/Zone-Output-Variables)    
            * [Yearly/Monthly](https://github.com/RHESSys/RHESSys/wiki/Zone-Output-Variables#monthly-and-yearly-output)    
            * [Daily](https://github.com/RHESSys/RHESSys/wiki/Zone-Output-Variables#daily-output)    
        * [Patch](https://github.com/RHESSys/RHESSys/wiki/Patch-Output-Variables)    
            * [Yearly](https://github.com/RHESSys/RHESSys/wiki/Patch-Output-Variables#yearly-output)    
            * [Monthly](https://github.com/RHESSys/RHESSys/wiki/Patch-Output-Variables#monthly-output)    
            * [Daily](https://github.com/RHESSys/RHESSys/wiki/Patch-Output-Variables#daily-output)    
        * [Stratum](https://github.com/RHESSys/RHESSys/wiki/Stratum-Output-Variables)     
            * [Yearly](https://github.com/RHESSys/RHESSys/wiki/Stratum-Output-Variables#yearly-stratum-output-variables)    
            * [Monthly](https://github.com/RHESSys/RHESSys/wiki/Stratum-Output-Variables#monthly-stratum-output-variables)    
            * [Daily](https://github.com/RHESSys/RHESSys/wiki/Stratum-Output-Variables#daily-stratum-output-variables)    
* Only code defined named variables can be output at the Basin level    
    * Variable name reassignment is not available at the Basin level    
    * Arithmetic expression is not available at the Basin level - variables can not be combined (i.e. added together, multiplied, etc...)    
    * If the desired output is a combination of multiple different variables, each variable must be output separately at the Basin level and combined post processing (i.e. if you want Basin level Stream Nitrate, output both hill.streamflow_NO3 and hill.gw.NO3out and combine post processing)    
    * If a variable is already combined at a sub-level, that combined variable is also available at the Basin level (i.e. Total plant carbon (cs.total_plantc) is a stratum variable that is the result of [combining 22 variables](https://github.com/RHESSys/RHESSys/wiki/Output-Variable-Information#total-plant-carbon). As this variable is already produced at the stratum level, it is also available aggregated to the Basin level, so there is no need to output all 22 variables necessary for total plant carbon, only the variable stratum.cs.total_plantc must be output at Basin level.)    
    * The sub-level name must be included as a prefix to its associated variable, i.e.     
        * streamflow is a Patch level variable - to output at the Basin level the variable must be listed as patch.streamflow    
        * if a variable is a sub-structure of a level, both the level and the sub-structure names must be included: soil nitrogen is a sub structure variable at the patch level - to output it at the Basin level the variable must be listed as patch.soil_ns.totaln   
