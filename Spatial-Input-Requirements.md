Spatial preprocessing can be done in any GIS.    
However, as this lab has a long tradition of utilizing GRASS GIS, due to:    
* the previous GRASS/RHESSys interface programs that were the only way to generate the worldfile and flowtable    
* the accessibility of GRASS to all users as a free and open source software suite    

[Steps for creating necessary RHESSys maps in GRASS GIS](grass-tutorial-for-creating-necessary-RHESSys-maps)    
(even if you do not plan to use GRASS as the program to generate your spatial inputs, this info may give you some guidance)
     
The [RHESSysPreprocessing](https://github.com/RHESSys/RHESSys/wiki/Worldfile#rhessys-preprocessing-in-r) in R program requires **rasters** to generate the worldfile and flowtable files that are necessary to run RHESSys. Any map being used must be exported from the GIS as a **raster** in a format supported by the R GDAL program - such as GeoTIFF's or ascii's.

At minimum, RHESSys requires the following maps to create the worldfile and flowtable:    
* DEM    
* Slope    
* Aspect    
>⚠️ By default, RHESSys expects aspect map input to be in GRASS GIS format.
GRASS GIS computes aspect counterclockwise from East: east=0/360 degrees, north=90 degrees, west=180 degrees, south=270 degrees.
By default, the RHESSysPreprocess/world_gen.R function adjusts the orientation to clockwise from North, with North=0, East=90, etc.
(The world_gen.R function - called by the RHESSysPreprocess function - includes a convert_aspect option which defaults to TRUE to tell Preprocessing that the input aspect map data should be converted from the expected GRASS GIS format (CCW EAST==0) to the 'normal' format needed for RHESSys (CW Noth==0).)    
**If aspect/horizon maps are created in a GIS other than GRASS, must include the convert_aspect=FALSE option in the RHESSysPreprocess command.** 
   
* Watershed basin area    
* Sub-basins within the watershed    
* Patches    
* Stream network    

If you are using the multi-scale routing setup and have more than one rule:   
* [ASP rules](https://github.com/RHESSys/RHESSys/wiki/MSR-application) (aspatial patch rules map)    

Highly recommended (worldfile can be generated without these, but they should be included for best performance):    
* [East and West Horizons](https://github.com/RHESSys/RHESSys/wiki/East-and-West-Horizon-Maps)    

Additional typical maps to consider when applicable:    
* Vegetation cover - when there are multiple vegetation types    
* Soils - when there are multiple soil types    
* Landuse cover - when there are multiple landuse types (i.e. forest, agriculture, urban)    
* Roads    
* Impervious areas (when incorporating urban areas and/or roads, you should also include a % impervious map for those areas)    
* Climate base station map when using multiple point data climate stations as input        

Any state variable can be defined with a map when spatial heterogeneity is desired for that variable.
