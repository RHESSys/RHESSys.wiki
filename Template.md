## Template    
Three things need to be initialized in the template (download the [Annotated_Template](https://github.com/RHESSys/RHESSys/files/2790415/Annotated_Template.pdf) or see at the end of this page):    

1. [World Spatial Objects](#definition-of-the-spatial-objects)    
2. [State Variables ](#initialization-of-state-variables)    
3. [Worldfile Header](#associating-definition-and-climate-files-with-spatial-objects)    


### 1. World Spatial Objects    
#### Definition of the spatial objects    
(in blue text in annotated template)        
Spatial definition of each _spatial world object_ (ie. basin, hillslope, zone, patch, and stratum) is identified by the lines that begin with an underscore (ie. **_basin**).  Each level in the spatial hierarchy is defined using a raster map. A specific format must be used to define the various partitions as follows:    

		spatial_level   map_name   extent    

_Spatial object_ indicates the **_level_** of the spatial heirarchy (i.e. _basin, _hillslope, etc...), and _map_name_ identifies the raster map that defines that spatial partition (**Note** that the exact map name must be used in the template, including any extension such as .tif or .asc - so if the map was exported from a GIS as a tif file and the name of the map is basin.tif - the full name basin.tif must be used to define the _basin spatial level). _Extent_ specifies the number of vertical layers defined at that particular level of the spatial hierarchy. The extent parameter allows for non-spatial partitioning at a given level in the spatial hierarchy. The current version of RHESSys only allows for non-spatial partitioning to occur at the stratum level (if including an understory/overstory). Thus, for all levels other than _canopy stratum_, extent should always be equal to 1, and set to 1 for stratum as well if not including an understory.    

### 2. State Variables
#### Initialization of state variables    
(in orange text in annotated template)    
Generally, there are two ways to initialize state variables: 1) assign a constant value, or 2) use a map to assign values. This allows landscape characteristics (i.e. soil/veg) to either be of one homogenous coverage type, or multiple types throughout the landscape - in which case you would reference a map containing multiple parameter ID's. The **parm_ID** used in the template corresponds to the **default_ID** in the associated _definition file_ (see [Linked by ID](https://github.com/RHESSys/RHESSys/wiki/Linked-by-ID) for more explanation). The format for state variables in the template is as follows:   
 
	    Variable_name   Function   Constant_Value/Map_Name      

_**A. Assign a constant value - example:**_  

Variable Name|Function|Constant Value or Map Name
-------------|--------|--------------------------
soil_parm_ID |   value|     3.0 
  
 
Assigning a ‘constant’ value of 3 (the default_ID for the soil type sandyloam) to the state variable **soil_parm_ID** within the **_patch** object level would indicate a consistent soil type (sandyloam) across the landscape.    

_**B. Use a map to assign values - example:**_    

Variable Name|Function|Constant Value or Map Name
-------------|--------|--------------------------
soil_parm_ID |   mode|    soils 
   

The map _soils_ is a map of multiple soil types across the landscape – where each soil type has a unique default_ID. The function _mode_ takes the modal values from the map used. There are different ways to use maps (mode, average, or with an equation). Note that for map ID's with variables that should not be averaged, mode must be used.    

### 3. Worldfile Header
#### Associating definition and climate files with spatial objects        
(in green text in annotated template)    
The beginning of the template file includes the information that will be contained in the [worldfile header](https://github.com/RHESSys/RHESSys/wiki/Worldfile-Header). It lists the climate base station and definition files that will be used to describe the parameters associated with the world objects. Each level of the spatial hierarchy (basin, hillslope, zone, patch, and stratum) has definition files associated with it. A climate base_station that links the zone level to the input climate data files must also be listed. The template header format lists the number of definition and climate files that correspond to a given object (i.e. number of soil or vegetation types, number of base stations), followed by the directory and names of the applicable definition files and base station file.      

See the annotated template (Annotated_Template.pdf) for further description of the template structure and content. It denotes the most commonly edited lines within the template. 

**ID’s**  
For state variables that may have multiple behavioral characteristics (like vegetation and soil) or temporal inputs (like climate), an ID establishes a link between the spatial extent of occurrence and the behavioral input information (linking together what’s happening to where it’s happening - see [Linked by ID](https://github.com/RHESSys/RHESSys/wiki/Linked-by-ID) for more information). A map delineates where something occurs, and the def files and clim files specify what or how something occurs in a location/area (i.e. a map indicates where a soil type of sandy loam occurs, and a def file specifies the behavior of that soil type).    
 
Each definition and climate base station file is assigned a unique ID. If a landscape characteristic is homogenous (i.e. one soil type, one veg type, or one set of climate inputs across the entire landscape), a single parameter ID (parm_ID) is used to define a state variable. If a landscape characteristic is heterogeneous (i.e. climate inputs from multiple sources, multiple soil/veg types, across the landscape), a map name that corresponds to multiple ID’s assigned in a GIS spatial layer is used to define a state variable.     

For example, if your model includes multiple vegetation types, you would need a raster map designating the spatial extent of each veg type - with a unique number identifying each type. You would then have a veg def file for each of those veg types, and each veg def file would be defined by a default_ID that corresponds to the parm_ID used in the GRASS map for that veg type; i.e. if your veg map uses the parm_ID 7 to designate areas of Douglas fir in your raster map, then use a default_ID of 7 in the def file veg_douglasfir.def.    

The worldfile header tells RHESSys what clim/def files to read in and where to find them. The corresponding ID assigned to a state variable and a clim/def file links the worldfile to the input def/clim file (worldfile indicates where a thing is occurring, and def/clim files indicates what or how a thing is occurring).    

State variables that are constant throughout the landscape are initialized by supplying an ID or a value. For just one veg type, only the ID of that veg type is necessary: 
   
	veg_parm_ID	dvalue 7    

Any state variable can be initialized with a map in order to introduce heterogeneity across the landscape. State variables that do not require additional input information will not have def files associated with them. For example, impervious areas can be included by initializing the state variable Ksat_vertical with a map of different values of permeability from 0 (completely impervious) to 1 (completely permeable); as an example:   
in a raster map - forest areas may be assigned a value of 1.0 (100% permeable), while rocky areas may be assigned a value of 0.10 (10% permeable). Template input:   

Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------ 
Ksat_vertical|	aver|	 permeable|    _heterogeneous_ cover initialized by **map** where the map has 2 values: 1.0 & 0.1    
Ksat_vertical|	value| 1.0	|_homogeneous_ cover initialized by **value**	
    
## Edit the template     
Edit each level of the spatial hierarchy to correspond with the appropriate map. For example, if you were using the hja example mapset, you would edit as follows:    

	_world hjabasin.tif 1    
		_basin hjabasin.tif 1    
			_hillslope bt1000.tif 1. (use subbasin rather than hillslope map here)    
				_zone  p30mcl.tif 1    
					_patch p30mdemcl.tif 1    
						_canopy_strata p30mdemcl.tif 1    

•	Within each of the basin, hillslope, zone, and patch levels, edit the z state variable to correspond to the DEM map:    

Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------   
z| aver| hjadem30m|     average of the DEM at that level    

•	Within the zone and patch levels, edit the slope state variable to correspond to the slope map: 
    
Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------ 
slope|	aver| slope|     (uses the average Slope)    

•	Within the zone level edit the aspect variable to correspond to the aspect map: 
    
Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------ 
aspect|	spavg|  aspect  slope|  (takes the spherical average - so for this state variable both maps are used)    

•	Within the zone level, edit the zone_basestation_ID state variable to use the base station ID or a base.stations map:  
  
Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------ 
zone_basestation_ID|	mode|	base.stations | use a map if multiple base stations are used
zone_basestation_ID| value | 101 | if only one climate station - just use the ID of the base station   

•	In this example - single values are used for soil and vegetation across the landscape (i.e. homogeneous soil & veg, only one type of soil, one type of veg):	    

Variable Name|Function|Constant Value or Map Name|Notes
-------------|--------|--------------------------|------ 
soil_parm_ID|		dvalue| 3.0| default_ID 3 in sandyloam soil def file   
veg_parm_ID|		dvalue| 7.0| default_ID 7 in Douglas fir veg def file  

•	Edit the **header** to include the appropriate def (soil_sandyloam.def, veg_douglasfir.def) and clim files (cs2met_base, vanmet_base).
    
Save the template with the prefix template and with any extension name you choose. This should be something to identify it, such as template.hja.    

### Annotated Template

[Annotated_Template.pdf](https://github.com/RHESSys/RHESSys/files/2790415/Annotated_Template.pdf)    
![anntemplate1](https://user-images.githubusercontent.com/3721146/51659336-0c495f00-1f5f-11e9-8534-88112d40ede3.jpg)    
![anntemplate2](https://user-images.githubusercontent.com/3721146/51659437-50d4fa80-1f5f-11e9-8064-d1fac049a382.jpg)    
![anntemplate3](https://user-images.githubusercontent.com/3721146/51659444-56324500-1f5f-11e9-9923-ec7dcce7139a.jpg)
