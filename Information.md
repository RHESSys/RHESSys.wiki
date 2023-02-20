## Additional Information 

### Canopy Strata Definition File Parameter epc.max_lai    
Recommend that this parameter not be set in the .def file, recommended to use the default value of 30. Allow the model to 'grow' the vegetation based on the other behavioral characteristics. This may only be used in cases where the LAI needs to be constrained for some reason.    

### Fire Definition File Parameter fire_write    
Internal WMFire output for debugging; should be 0 unless testing.   
If fire_write parameter is set to: 
* fire_write 0 = no detailed fire output    
* **fire_write 1 = outputs fire size in pixels** - setting fire_write to 1 will output a file called FireSizes1.txt that will indicate if there were any ignitions on the landscape per month and if any pixels burned or not (not every ignition results in a fire). Recommend generating this file if you want to see if/when any fires occurred.    
This file is useful in calculating the natural fire rotation (aka fire return interval), as well as calculating fire probability.    
FireSizes1.txt does not include header information. The column headings are: Size, Year, Month, Wind direction, Wind speed, Number of ignitions.      

Size|Year|Month|Wind Direction|Wind Speed|Number of ignitions    
----|----|-----|--------------|----------|-------------------|    
0   |1984|9    |4.33293       |3.64981   |0    
10  |1984|10   |1.31151       |6.1464    |2    
0   |1984|11   |3.64495       |2.19864   |3    

> To convert Size output to hectares burned - multiply the Size in pixels by 0.09, i.e.  if model Size output variable is 25: 25*0.09=2.25 hectare size fire

* fire_write 2 = outputs three grids of burn/grid iteration, will produce grids for every month (so this can generate a lot of files!)        
* fire_write 3 = outputs all grids that RHESSys fed into WMfire, this will generate the most detailed fire output--this is additional WMFire output, not RHESSys     

