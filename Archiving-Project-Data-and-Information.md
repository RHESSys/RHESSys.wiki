## What to save

Maps used to create RHESSys input files (as ascii files), and projection/resolution information    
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
(Maps can be exported from GRASS with the r.out.ascii (rasters) and v.out.ascii (vectors) commands, i.e.:
r.out.ascii input=dem30m output=dem30m.asc (export 30m DEM raster)
r.out.ascii input=basin.w8 ouput=w8basin.asc
r.out.ascii input=p.30m.h200.cl output=patch.asc 
v.out.ascii input=clim_stations output=climstations.asc

Worldfile    
Flowtable    
Definition file parameters    
Climate Files    
RHESSys command line script   
RHESSys version    
R dataset containing top calibration results and output used to make figures/tables    
R Command line scripts to create figures/tables