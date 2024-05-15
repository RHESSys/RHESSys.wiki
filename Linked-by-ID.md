Each level of the spatial hierarchy has [definition files](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files) associated with it (zone also has [climate files](https://github.com/RHESSys/RHESSys/wiki/Climate-Inputs) associated with it), linked by a parameter ID (parm_ID):    

Basin level: basin_parm_ID    
Hillslope level: hill_parm_ID    
Zone level: zone_parm_ID & zone_basestation_ID    
Patch level: soil_parm_ID & landuse_parm_ID    
Canopy_strata level: veg_parm_ID    

These parameter ID state variables are defined by an ID which corresponds to the associated ID in a definition (default) file, as well as a base station ID that references climate files. The definition files contain parameters describing typical behavioral characteristics.    

### Climate    
The **_zone** spatial level includes a state variable called _zone_basestation_ID_ - typically defined by a number representing a single base station ID (multiple base stations can be used when data from multiple stations exists within a watershed - in which case a [map of ID's](https://github.com/RHESSys/RHESSys/wiki/GRASS-tutorial-for-creating-necessary-RHESSys-maps#multiple-base-station-map) would be necessary defining areas to which each base station input will be applied). This same ID is assigned to both the _zone_basestation_ID_ state variable in the worldfile and the _base_station_ID_ in the climate Base Station file.    


### Vegetation    
For example, the **_canopy_strata** spatial level includes a state variable called _veg_parm_ID_ - it can be defined either by a single ID (homogeneous vegetation), or a map of multiple ID's (when there are multiple vegetation types in the landscape).    

If using a single vegetation type, i.e. deciduous with an ID of 3, the _veg_parm_ID_ is defined by a value of 3.0 (in the _template_, which will assign it in the _worldfile_):

    veg_parm_ID value 3.0    

This will reference the [_veg_deciduous.def_](https://github.com/RHESSys/ParameterLibrary/blob/master/Stratum/veg_deciduous.def) file (directory/file name must be listed in the _worldfile_ header so RHESSys knows where to locate the file), which contains the parameter _stratum_default_ID_ with a value of 3.0.    
This is how the _worldfile_ knows what behavioral parameters to use for a particular kind of vegetation for a __canopy_strata_ defined as 3.0 (i.e. deciduous).

For state variables that may have multiple behavioral characteristics (like vegetation and soil) or temporal inputs (like climate), an ID establishes a link between the spatial extent of occurrence and the behavioral input information (linking together what’s happening to where it’s happening). A map delineates where something occurs, and the def files and clim files specify what or how something occurs in a location/area (i.e. a map indicates where a soil type of sandy loam occurs, and a def file specifies the behavior of that soil type).     

When there are multiple types of something (veg, soil, landuse), the parm_ID state variable is linked with the map of multiple ID's (in the _template_, which will assign it in the _worldfile_) by:     

     veg_parm_ID mode VEG_MAP
 
Each definition and climate base station file is assigned a unique ID. If a landscape characteristic is homogenous (i.e. one soil type, one veg type, or one set of climate inputs across the entire landscape), a single parameter ID (parm_ID) is used to define a state variable. If a landscape characteristic is heterogeneous (i.e. climate inputs from multiple sources, multiple soil/veg types, across the landscape), a map name that corresponds to multiple ID’s assigned in a GIS spatial layer is used to define a state variable. 

For example, if your model includes multiple vegetation types, you would need a map designating the spatial extent of each veg type - with a unique number identifying each type. You would then have a veg def file for each of those veg types, and each veg def file would be defined by a parm_ID that corresponds to the parm_ID used in the map for that veg type; i.e. if your veg map uses the parm_ID 7 to designate areas of Douglas fir in your map, then use a stratum_default_ID of 7 in the def file veg_douglasfir.def.

The worldfile header tells RHESSys what clim/def files to read in and where to find them. The corresponding ID assigned to a state variable and a clim/def file links the worldfile to the input def/clim file (worldfile indicates where a thing is occurring, and def/clim files indicate what or how a thing is occurring).

### Connections

![ID_diagram](https://user-images.githubusercontent.com/3721146/126724297-89b1eb03-4c00-4f69-bffc-3e54b5962563.jpg)