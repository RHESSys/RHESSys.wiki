# Additional Information on definition (default) file parameters    

1. [Canopy Strata parameters](#canopy-strata-parameters)    
2. [Fire parameters](#fire-parameters)    
3. [Landuse parameters](#landuse-parameters)    

# Canopy Strata parameters     

### Canopy Strata Definition File Parameter epc.max_lai    
Recommend that this parameter not be set in the .def file, recommended to use the default value of 30. Allow the model to 'grow' the vegetation based on the other behavioral characteristics. This may only be used in cases where the LAI needs to be constrained for some reason.    

### epc.height_to_stem_coef    
Find data on the approximate height (in meters) and above ground biomass (in kg/m2) of the vegetation of interest.    
Divide biomass by 2 to use in below equation    
epc.height_to_stem_coef = height/biomass (i.e. biomass/2)    


# Fire parameters    

### Fire Definition File Parameter fire_write    
Internal WMFire output for debugging; should be 0 unless testing.   
If fire_write parameter is set to: 
* fire_write 0 = no detailed fire output    
* **fire_write 1 = outputs fire size in pixels** - setting fire_write to 1 will output a file called FireSizes1.txt (default output name) that will indicate if there were any ignitions on the landscape per month and if any pixels burned or not (not every ignition results in a fire). Recommend generating this file if you want to see if/when any fires occurred (i.e. for calculating fire return interval (FRI) or burn probabilities).    
Use in conjunction with the fire_size_name parameter when separate FireSizesX.txt output files are necessary (when running simultaneous simulations & generating output).    
This file is useful in calculating the natural fire rotation (aka fire return interval), as well as calculating fire probability.    
FireSizes1.txt does not include header information. The column headings are: Size (# of pixels burned), Year, Month, Wind direction, Wind speed, Number of ignitions.      

Size|Year|Month|Wind Direction|Wind Speed|Number of ignitions    
----|----|-----|--------------|----------|-------------------|    
0   |1984|9    |4.33293       |3.64981   |0    
10  |1984|10   |1.31151       |6.1464    |2    
0   |1984|11   |3.64495       |2.19864   |3    

> NOTE: To convert Size output to hectares burned - multiply the Size in pixels by 0.09, i.e.  if model Size output variable is 25: 25*0.09=2.25 hectare size fire.    
NOTE: To calculate a fire return interval: FRI = Pixels in watershed/(total pixels burned over all runs/total simulation years of all runs)    
If running a mixed resolution watershed, i.e. riparian area is 30meters and upland area is 90meters - account for the number of pixels -
a 30 meter patch is one pixel, a 90 meter patch (30x30m) is nine pixels    
To calculate percent of watershed burned: (# of pixels burned/# of pixels in watershed)*100    

* fire_write 2 = outputs three grids of burn/grid iteration, will produce grids for every month (so this can generate a lot of files!)        
* fire_write 3 = outputs all grids that RHESSys fed into WMfire, this will generate the most detailed fire output--this is additional WMFire output, not RHESSys     

### Fire Definition File Parameter fire_size_name    
Use in conjunction with fire_write parameter when it is set to 1    
* Number to assign to FireSizes*X*.txt filename (default output file will be FireSizes1.txt - if separate output files are needed, assign number to this parameter to generate FireSizes2.txt, etc....).    
* This is for running parallel replicates.    
* Output is appended to this file every time WMFire is called.    
* Default number assigned to FireSizes*X*.txt name is 1, so if running multiple simulations at the same time, all output will be written to the same file, potentially overwriting output from other runs, or adding duplicate temporal output.    
* When running multiple simulations at the same time, create a unique fire.def file for each simulation, assign a different number to the fire_size_name parameter in each fire.def file - also generate a header file for each instance referring to the associated fire.def file    

### Fire Definition File Parameter mean_ign    
Set this parameter value to simulate the historic fire frequency (fire return interval - FRI) for the area being modeled.    
The natural fire rotation (or FRI) for the area of interest can be determined with data from [LANDFIRE](https://www.landfire.gov/). ([Notes on downloading the data](https://github.com/RHESSys/RHESSys/wiki/Landfire-Data)).      
The mean_ign parameter value can be calibrated for by running the model multiple times with a potential value. The model must be run many times with a potential mean_ign value as each instance of ignition is random, and may or may not produce a fire. An average over many attempts is necessary to determine if a mean_ign value actually produces a particular FRI. For example:        
Run the model for 100 years, repeat the simulation 100 times with the same **mean_ign** value (i.e. 2.5), output the FireSizes.txt file (by setting fire_write parameter to 1).    
To find the modeled FRI - you need the total number of pixels burned over all simulations, the total number of years over all simulations, and the number of pixels in the watershed.    
Calculate the AVERAGE number of pixels burned over 100 years (from the _Size_ variable in the _FireSizes.txt_ output file) across all 100 runs (i.e. the average number of pixels that burn over 100 years: in run 1 - 8160 pixels burned over 100 years, in run 2 - 10450 pixels burned over 100 years (so that is a total of 200 years run), etc... (8160+10450)/200 = 93.05 AVERAGE number of pixels that burn over a 100 year simulation).   
 

```
FRI = (Pixels in watershed / (total pixels burned over all simulations/total years of all simulations)         
```    
For example:    
total watershed pixels=6062    
total number of pixels burned over all (two) simulations=18610 (8160+10450)    
total number of years simulated over all (two 100 year) simulations=200    
6062/(18610/200) =  65.14777 FRI    

i.e. in R/Rstudio:    
FS = all FireSize.txt files    
number_ws_pixels = 6062    
total_years = length(FS$month)/12    
mean_pix_burned = sum(FS$size)/total_years    
wrf_fri = number_ws_pixels/mean_pix_burned    
```
FRI = 6062/93.05    
65 year Fire Return Interval (produced by the mean_ign parameter value used in the fire definition file)
```    

# Landuse parameters    

### Landuse definition file parameters sh_g & sh_l    
For all **Patch Families** in a _zone_, water is routed between patches within each patch family. Routing is based on pseudo-root access, and has distinct rules for root, unsaturated, and saturated zones, and transfers between patches are modified by **sh_l** and **sh_g** coefficients (found in the Landuse definition file). These parameters set the rate of water transfer between patches.    
**For most applications, both of the parameters should be set to the same value**.    
These coefficients allow for certain asymmetric situations where a specific patch can only lose water (like a roof) - in which case the parameters may vary.    

sh_g : Value, 0-1, that multiplies the amount of water that would be transferred when a patch is gaining water (ie is below the mean water content for the patch family). At 0 this prohibits gaining water, at 1 this allows unrestricited gains.    

sh_l : Value, 0-1, that multiplies the amount of water that would be transferred when a patch is losing water (ie is above the mean water content for the patch family). At 0 this prohibits losing water, at 1 this allows unrestricited losses.    

### Landuse definition file parameter shading_flag    
Adds shading by modification of the horizon for patches within the patch family, based on relative heights (assuming 3/4 of height is where the canopy actually effectively shades) of the patches, and their density, finding a rough angle that is compared to the exisitng horizon angle. Angles greater than the horizon modify direct PAR and kdown assuming a normal distribtion of over the day.    



***


# Additional information regarding RHESSysPreprocess arguments    
By default, RHESSys expects aspect map input to be in GRASS GIS format.    
If aspect/horizon maps are created in a GIS other than GRASS, must include the convert_aspect=FALSE option in the RHESSysPreprocess command.    
GRASS GIS computes aspect counterclockwise from East: east=0/360 degrees, north=90 degrees, west=180 degrees, south=270 degrees.    
By default, the RHESSysPreprocess/world_gen.R function adjusts the orientation to clockwise from North, with North=0, East=90, etc.    
If aspect map generated in standard GRASS GIS fashion, convert_aspect is defaulted to TRUE and not necessary to include option in the RHESSysPreprocess/world_gen.R function(s).    
(The world_gen.R function - called by the RHESSysPreprocess function - includes a convert_aspect option which defaults to TRUE to tell Preprocessing that the input aspect map data should be converted from the expected GRASS GIS format (CCW EAST==0) to the 'normal' format needed for RHESSys (CW Noth==0).)    


***

# Additional information regarding command line arguments     

-climrepeat : If this flag is set and end date goes beyond the end date of input clim sequence, RHESSys will
repeat the sequence - RHESSys will find the next "day" in original sequence that is consecutive in terms of month and day (after the end date of the original sequence). RHESSys uses this as the start date for the repeat.     
For example - if the input climate files end date is on July 25, 2016 and the end date of the RHESSys simulation is beyond that day, for example Dec 25, 2100, RHESSys will find the first occurrence of July 26 in the original climate sequence and use that to add as the place to start in order to extend the climate sequence to Dec 25, 2100.
If RHESSys can't find a July 26th in original climate sequence - the simulation will end with an error message.    
