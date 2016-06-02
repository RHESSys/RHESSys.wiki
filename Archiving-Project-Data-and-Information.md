## What to save
* Worldfile (and Template?)   
* Flowtable (and text file of the maps used to make it?)   
* Definition file parameters           
* Climate Files    
* Observed Files
* RHESSys command line script   
* SHA ID (Secure Hash Algorithm) for the RHESSys version used (in a text file? or the link to the version?)   
* R dataset containing top calibration results and output used to make figures/tables, and the R code to produce the figures/tables (suggest using Rstudio)    
* Maps used to create RHESSys input files (as ascii files), and projection/resolution information    
  * DEM
  * Basin
  * Hillslope
  * Zone
  * Patch
  * Canopy Strata
  * Slope/Aspect
  * East/West Horizons
  * Soil/Vegetation 
  * Roads
  * Landuse
  * Any other maps used in the creation of the worldfile/flowtable 
  * Important vector maps, i.e. gage and/or climate station locations       

Maps can be exported from GRASS with the r.out.ascii (rasters) and v.out.ascii (vectors) commands, i.e.:    
r.out.ascii input=dem30m output=dem30m.asc (export 30m DEM raster)    
r.out.ascii input=p.30m.h200.cl output=patch.asc (export the patch map)     
v.out.ascii input=clim_stations output=climstations.asc    

## Where to save    
Use a service such as figshare