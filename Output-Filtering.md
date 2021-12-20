You will need a filter - a text file which includes the output filter options.    

There are 3 parts to a filter:
1. **timestep**:  specify daily or monthly, etc...
2. **output**:     
   a. _format_: specify the output format you want (i.e. csv),     
   b. _path_: specify the path where to write the output to (i.e. the _out_ directory),     
   c. _filename_: specify the prefix you want to give to the output filename (so if you tell it you want _csv_ format with a filename prefix of _W8_basin_daily_, a file titled _W8_basin_daily.csv_ will be produced in the directory you specified)    
3. **level**: simply list the spatial level you want: _basin_, _hillslope_, _zone_, _patch_, _stratum_ (you don't write the word level - you just put the name of the spatial level you want   
   a. _ids_: indicate what spatial ID's (ids) t to output (if you are requesting basin output, the _ids:_ option would just be 1 since there is only 1 basin, if you want hill/patch/stratum output and you want ALL patches or stratum, _ids:_ would be 1 - BUT if you only wanted specific patches you would list the 'address' of those patches: the basinID, hillslopeID, zoneID, and patchID for each patch you want output for - so if you wanted output for patch 123 that lives in zone 123, that lives in hillslope 12, that lives in basin 1 - you would define the ids: options as: 1:12:123:123)    
   b. _variables_: list the variables you want to output    
pretty much all processing inside RHESSys is done at the sub-levels to basin, i.e. in the patch or stratum levels.
so if you want output aggregated to basin level, you must first give the spatial level the processing is done followed by a dot (.) then the exact variable name. for example - streamflow is processed at the patch level, so if you want basin level streamflow (and you listed basin as the spatial level), then the variable must be written as patch.streamflow. if you are requesting spatial level patch output, (rather than basin) then you just list the name of the variable in patch and don't need the prefix.    


On the command line include the -of option followed by the name of the filter textfile, i.e.:    
-of tecfiles/filter.yml    
continue to include the standard tecfile as well to indicate the date & type of output.    
**DO NOT** include the command line option for spatial level of output, i.e. -b, -h, -z, -p, -c    
as the spatial level of output is now designated in the output filter.    
**DO** continue to include the growth command line output option (-g) if you want growth.    


Example filter text file with several different types of filters.    
you need to know where your variables of choice are processed (or if the output you are eventually after is comprised of several variables that will then need to be combined post output).     
some variables are subroutines at a processing level as well - so may need 2 prefixes.    

for example, streamflow is processed at the patch level.    
for basin level output = patch.streamflow    
for patch level output = streamflow    

nitrification is a subroutine at the patch level:    
for basin level output = patch.ndf.sminn_to_nitrate    
for patch level output = ndf.sminn_to_nitrate    
(ndf is the abbreviation for the Nitrogen daily flux subroutine)    

these state variables can all be found in rhessys/include/rhessys.h