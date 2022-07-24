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
* Watershed basin area    
* Sub-basins within the watershed    
* Patches    
* Stream network    

If you are using the multi-scale routing setup and have more than one rule:   
* [ASP rules](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing-(MSR)) (aspatial patch rules map)    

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
