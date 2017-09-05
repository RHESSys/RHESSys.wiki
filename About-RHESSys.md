RHESSys is a GIS-based, hydro-ecological modeling framework designed to simulate carbon, water and nutrient fluxes. RHESSys combines both a set of physically based process models and a methodology for partitioning and parameterizing the landscape. It's architecture models the spatial distribution and spatial-temporal interactions between the different processes at the watershed scale. RHESSys, as described here, presents a significant modification of earlier versions of RHESSys as described in Band et al., (1991, 1993) and referenced by Mackay and Band (1997), Creed and Band (1998) etc..
    
RHESSys process models have been adapted from several pre-existing models. Specific algorithms within these original models have been modified to reflect various developments in the associated literature or to fit within the RHESSys modeling framework. The original process models include the following:    

 * The MTN-Clim model (Running et al, 1987) uses topography and user supplied base station information to derive spatially variable climate variables such as radiation and to extrapolate input climate variables over topographically varying terrain.    
 * An ecophysiological model is adapted from BIOME-BGC (Running and Coughlan, 1988; Running and Hunt, 1993) to estimate carbon, water and potentially nitrogen fluxes from different canopy cover types.    
 * Distributed hydrologic models � The original RHESSys utilized a single approach, TOPMODEL, to model soil moisture redistribution and runoff production. We now include two approaches:    
   *  TOPMODEL (Beven and Kirkby, 1979) is a quasi distributed model. TOPMODEL distributes hillslope soil moisture based on a distribution of a topographically defined wetness index.    
   * An explicit routing model is adapted from DHSVM (Wigmosta et al., 1994) which models saturated subsurface throughflow and overland flow via explicit connectivity. An important modification from the grid-based routing in DHSVM is the ability to route water between arbitrarily shaped surface elements. This allows greater flexibility in defining surface patches and varying shape and density of surface tessellation.    

    
[Summary of RHESSys Algorithms ](http://fiesta.bren.ucsb.edu/~rhessys/setup/downloads/files/RHESSysTagueEA2004.pdf)     
Tague, C., Band, L. (2004) RHESSys: Regional Hydro-ecologic simulation system: An object-oriented approach to spatially distributed modeling of carbon, water and nutrient cycling, Earth Interactions 8(19): 1-42.    
(*recent versions of the code have updated the representations of a number of different processes - including rooting zone soil moisture, root growth, lake/detention store evapotranspiration, litter processes, denitrification and others.)    

Associated with the RHESSys simulation are a number of GRASS interface programs which organize input data into the format required by the RHESSys simulation model. These include a standard GIS-based terrain partitioning program, r.watershed, and other basic GIS routines as part of the GRASS GIS system and two RHESSys specific programs:    
1. GRASS2WORLD (derives landscape representation from GIS images)    
2. CREATE_FLOWPATHS (establishes connectivity between spatial units)    

These programs include methods for partitioning a landscape into hydrologically distinct units, establishing the connectivity between the units and determining how input data should be assigned to the RHESSys framework.