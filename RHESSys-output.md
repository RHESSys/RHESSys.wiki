####Output and Run-time options    
TOGETHER, the TEC file and options on the RHESSys command line determine what results are written to the output files (temporally and spatially).       
TEC file – determines the TIMING of output    
RHESSys command line options – determine the SPATIAL scale of output     
   	    -b = basin output    
	    -g = growth output    
	    -h = hillslope output    
	    -z = zone output    
	    -p = patch output    
	    -c = stratum output 

Output files for each of the four TEMPORAL levels will **always** be built and written to the output directory.    
Temporal output file extensions:        
.hourly    
.daily    
.monthly    
.yearly    

However, result data will not be written to a temporal output file unless it is specified in the TEC file. For example, if only print_daily_on is included in the TEC file, only the .daily file will have results written to it, and the .hourly, .monthly, and .yearly files will be empty.

Additionally, SPATIAL level output files will only be constructed when the corresponding command line option is included on the RHESSys command line (basin, hill, zone, patch, stratum, and growth output is also available for a number of the spatial/temporal combinations). If only the -b command line option is included on the command line, then only the basin output files will be built.

**Example:**    
TEC events print_daily_on & print_daily_growth_on are included in the tecfile.    
Options -b & -g are included on the RHESSys command line.   
 
Output files constructed | Data written
|-------------------------|--------------|    
Prefix_basin.hourly|empty 
Prefix_basin.daily|Results
Prefix_basin.monthly|empty
Prefix_basin.yearly|empty
Prefix_grow_basin.hourly|empty
Prefix_grow_basin.daily|Results
Prefix_grow_basin.monthly|empty
Prefix_grow_basin.yearly|empty   

(Output files for each definition file used as input are also constructed.)

To see what variables are associated with each spatial/temporal output file:    
http://fiesta.bren.ucsb.edu/~rhessys/appendices/appendix_c_output/appendixc.html    

Maintenance is suggested on a regular basis to eliminate empty files (the output directory can get very crowded!)

Suggestion for organizing output automatically    
In the RHESSys command line script file, include commands to automatically delete empty files (ie. if only daily output is being written to the out directory, include the following commands:    

    rm ../out/*hourly    
    rm ../out/*monthly    
    rm ../out/*yearly    

Output files are constructed for each definition parameter file used as input. So if you have one basin def file, one hillslope def file, one zone def file, two landuse def files, three different soil def files and seven different vegetation def files as input - then fifteen different output parameter files will be constructed. Each of these will output parameter values that were used in the simulation, which is wonderful for documentation/records - but can over populate the output directory.    
One way to manage these files is to include commands in the RHESSys command line script file that automatically write all of this data to just one file rather than fifteen separate files.    
To write all parameter data to one file, include the following commands:    

    pr -F ../out/output_prefix*params > ../out/output_prefix.ParsUsed    
    rm ../out/output_prefix*params        
    (where output_prefix is the prefix name you assigned to the output with the -pre command line option)

Basin Daily Output    
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|    
day 
month 
year 
basinID 
pot_surface_infil 
snow_thr

   