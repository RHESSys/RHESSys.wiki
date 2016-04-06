### ASCII Gridded Climate Data    
Climate data in gridded form is not tied to any particular met station, but is a grid of climate data over the watershed such as an interpolation between multiple climate stations, or downscaled data from a climate model. While it is possible to fake gridded climate data by representing each grid cell as a unique climate station, using gridded climate files is easier to work with.

Gridded climate data will have only a single base file, and a single file for each climate variable. The base file is identical to that of non-gridded climate data, except that the first line that set the base station id is replaced with a line specifying the total number of grid cells. So if you had a gridded climate dataset identical to the one specified above, but with 4 cells, your climate base file would be:

|Input|Description|    
|---------|---------|    
4| grid_cells    
100.0| x_coordinate    
100.0| y_coordinate    
22.9| z_coordinate    
2.0| effective_lai    
22.9| screen_height    
clim\rbw_prime_annual| annual_climate_prefix    
0| number_non_critical_annual_sequences    
clim\rbw_prime_monthly| monthly_climate_prefix    
0| number_non_critical_monthly_sequences    
clim\rbw |daily_climate_prefix    
2    | number of optional inputs
ndep_NO3  | extension of optional input  
ndep_NH4   |extension of optional input 
0    | number of non critical hourly sequences
clim\rbw_prime_hourly| hourly_climate_prefix    
0| number_non_critical_hourly_sequences    

******************
The climate variable files will look similar to those from the standard met station based climate input with three important differences.     
(1) The first line specifies the total number of grid cells at the top of the climate file.     
(2) The third line (date on the second line) specifies the grid cell index for each column of data. These numbers must match up with the values of the GIS map specified as the base_station_ID variable in your template file.     
(3) The fourth line is the elevation for the grid cell, which will also match the values of your zone elevations within your world file.

The following is a climate file with four grid cells with index numbers 1-4, their elevations, and four climate data values specific to their cell:

The Data:    

|Grid Cell Index | Elevation | Climate Data for each Grid Cell|    
|----------------|-----------|--------------------------------|      
1	| 100.1	| 24, 24, 21, 19	    
2	| 200.2	| 26, 25, 23, 21	    
3	 |300.3	| 27, 25, 22, 19    
4	| 400.4	| 23, 21, 22, 18    



### _What the formatted input climate files look like:_

  
    4        
    1986 1 1 1        
    1 2 3 4    
    100.1 200.2 300.3 400.4    
    24 26 27 23    
    24 25 25 21    
    21 23 22 22    
    19 21 19 18    
    …

### Running RHESSys with ASCII Gridded Climate Data    
Edit your template file to refer to the climate base file.    
When running RHESSys, use the command line option '-asciigrid' and RHESSs will properly deal with your ASCII gridded climate data.