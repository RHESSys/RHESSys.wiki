1. [RHESSys Preprocessing in R - WorldGen/Flownet](#rhessys-preprocessing-in-r)    
2. [GRASS GIS interface program - grass2world](#grass2world)


## RHESSys Preprocessing in R    
Create a worldfile and flowtable with the new RHESSys Preprocessing R program.        
These instructions are meant to be used with [RStudio](https://github.com/RHESSys/RHESSys/wiki/Installing-RHESSys-and-associated-programs#3-r-statistical-program) (you must first have R installed to run Rstudio).

**_Compatibility_**    
* Developed using R Version 3.4.0. May be incompatible with older R versions (some packages or updates that the WorldGen program requires may not be available in older versions.)    
* Compatible with raster data - tested with GeoTIFF and ascii formats. (recommended)    
* Compatible with GRASS GIS - versions 6.4.x and 7.x. 

**_Package Contents_**    
Package contains a few main components:    
* RHESSysPreprocess.R - An all-in-one function that runs both world_gen.R and CreateFlownet.R    
* world_gen.R - Creates a worldfile for use in RHESSys (replaces g2w (Grass2World) GRASS GIS program)    
* CreateFlownet.R - Creates a RHESSys flowtable (replaces cf (Create Flowpaths) GRASS GIS program)

Additionally, the package contains a variety of functions that constitute the above functions.    
Of note are:    
* template_read.R - Reads a template file and produces a clean template in list form, indices of levels and variables, and maps.    
* GIS_read.R - Reads the type of GIS input (raster or from GRASS mapset) and produces a LargeSpatialGridDataFrame containing all maps.    
* build_meta.R - Builds a metadata file, automatically generates most fields.

**_Installation_**    
Installation/loading of this package can be done a few ways:    
1) Install package (easiest & recommended)    
* Open **RHESSysPreprocessing.Rproj** - found in the RHESSys code download, within the directory RHESSysPreprocessing    
  (i.e. in a finder winder, navigate to the directory where RHESSys code was downloaded (i.e. rhessys_git if cloned, RHESSys-master or RHESSys-develop if zip file download) - within the directory of RHESSys code, look in the subdirectory RHESSysPreprocessing - open **RHESSysPreprocessing.Rproj**; i.e. under rhessys_git/RHESSysPreprocessing, click on RHESSysPreprocessing.Rproj to open in RStudio)   
* Under the "Build" menu, select "Install and restart". This installs the package effectively like it's an R package downloaded from CRAN.    
* Close the package (under "File" - "Close Project")    
* If necessary, create a new project (Rstudio menu: File/New Project) or change directory to an existing project (Rstudio menu: Session/Set Working Directory/Choose Directory)
* Load the RHESSys Preprocessing package with the R command:    
  `library(RHESSysPreprocessing) `   
2) Source the functions    
* For each function needed, use source() to load it. This will present problems if dependent functions are not loaded.    
3) Run from within the RHESSysPreprocessing project    
* Open RHESSysPreprocessing.Rproj    
* Under the "Build" menu, select "Load All"    

#### Instructions for use    
Prerequisites:     
* Input spatial data must be generated in a GIS prior to running the RHESSys Preprocessing program. This includes all the hierarchal level maps (world, basin, hillslope, zone, patch, canopy stratum) as well as maps of DEM, aspect, slope, east and west horizon, and any other maps used in the template.    
The world_gen.R program requires raster data.    
* Recommend that all necessary maps are exported from GIS program as GeoTIFF's, ascii's, or other compatible format.    
For example, to export raster as an ascii file from GRASS GIS: `r.out.ascii input=dem30m output=dem30m.asc `   
* Template - template must point to the spatial data you want to use, i.e. levels and state variables defined by applicable map names.    
If maps were output from GIS, be sure template map names exactly match output map names, i.e. if output DEM map name is dem30m.asc, be sure to set template state variable z to the name dem30m.asc         
* Additional map(s) for flowtable - stream map (required), and potentially roofs, roads, and impervious area (optional - only necessary if your project calls for these) must be generated as well.    

1) Method 1: All-in-one (creates both worldfile and flowtable, as well as a metadata file)    
* Open the set-up/example run script "run_RHESSysPreprocess.R"    
(in the Rstudio tab pane 'Files/Plots/Packages/Help' located in the lower right corner by default, under the Files tab  navigate to the RHESSysPreprocessing directory, click on run_RHESSysPreprocess.R and the script will open in the Rstudio source editor pane located in the upper left corner by default)    
* Follow the instructions included in the script    
* Edit the necessary lines to correspond to your project    
  (lines in the run_RHESSysPreprocess.R script that do not start with #    
   Set Variables under #Load Package, #Filepaths, #Spatial Data (if using rasters exported from a GIS, only need to set the variables listed under Raster and not those listed under GRASS GIS), #Template, #Name, #Overwrite, #Streams    
* The command at the end of the script will run RHESSysPreprocess.R, and produce a worldfile and flowtable.    
  To also output a worldfile header, include the header=TRUE option.    
* NOTE: if you encounter an 'Error in RHESSysPreprocess' error - this may be due to an issue with the order of arguments when the function is called. In this event, run the command as follows:  

`RHESSysPreprocess(name="directory & prefix to give to world/flowtable",type="raster",typepars="directory where spatial data is",template="directory & name of template",overwrite=FALSE,streams="name of streams map",header=TRUE)`    

for example:
`RHESSysPreprocess(name="RHESSysFiles/hja",type="raster",typepars="SpatialData",template="worldfiles/templates/template.hja",overwrite=FALSE,streams="streams.asc",header=TRUE)`   

This will create a worldfile (i.e. hja.world), header file (i.e. hja.hdr), flowtable (i.e. hja.flow), and a meta data file that contains the input used to create these files with the RHESSysPreprocessing program.

2) Method 2: run separately    
        2a) Create worldfile    
                - Open the set-up/example script "run_world_gen.R"    
                - Follow the commented directions to run world_gen.R    
                - Script will produce a worldfile.  Additionally, a hidden folder ".extra_files" will be produced to store files needed for CreateFlownet.R    
        2b) Create flowtable    
                - Open the set-up/example script "run_CreateFlownet.R"     
                - Follow the commented instructions to rune CreateFlownet.R    
                - Script will produce a flowtable    

Additional information on each function can be found in the R documentation by using help(RHESSysPreprocess), help(world_gen) or help(CreateFlownet).


## Grass2World    
Create a worldfile with the grass2world (g2w) GRASS GIS interface program.    

Be warned that the grass2world parser program is not flexible when it comes to file layout, so be careful when creating your template files. The template file is parsed based on the order in which variables occur, and all fields must be specified.

WARNING!
Worldfiles are currently incompatible between minor version releases of RHESSys. This means if your worldfile is formatted to run under 5.12 , it will probably not run under 5.19 as additional state variables were added.

### To create a worldfile    
you run the grass2world (g2w) program from within the GRASS program.    
You must either be within the same directory where the template resides, or you will need to furnish g2w with the path to where your template resides. i.e.:    
>GRASS> g2w -t template_name -w worldfile_name
    
>for example: g2w -t template.hja -w world.hja.30m

(GRASS> indicates that you should be running the g2w command from within the GRASS terminal window; g2w calls the program (so you must have set up your system to automatically find the program, or you will need to give the full path to where the g2w executable resides); -t is the command line input option for the template followed by the template name (that you have edited to include all the correct map names that exist in your GRASS dataset); -w is the command line output option for the worldfile that will be created by g2w followed by the name you want it to have)

### Format (template/worldfile)    
A world file consists of three parts. First, there are two dates giving the start and end time of the simulation (the dates no longer exist in the worldfile as of version 5.18).    
Second, is a list of support files, such as definition files and meteorological station information that grass2world must incorporate (the header information).    
The last, and largest section, sets initial values for various parameters (state variables) at various spacial levels.    
A generic template file would be layed out like so:


    number of basin defs
    ..paths to basin defs
    number of hillslope defs
    ..paths to hillslope defs
    number of zone defs
    ..paths to zone defs
    number of soil defs
    ..paths to soils defs
    number of landuse defs
    ..paths to landuse defs
    number of vegetation defs
    ..paths to vegeation defs
    number of met stations
    ..paths to met stations
    _world map extent=1
	    _basin map extent=1
	    basin variable function parameters
		    _hillslope map extent=1
		    hillslope variable function parameters
			    _zone map extent=1
			    zone variable function parameters
				    _patch map extent=1
				    patch variable function parameters
					    _stratum map extent={integer >0}
					    stratum variable function parameters    



### State Variables for each level of the hierarchy    
(use scroll bar at bottom of table to see Stratum variables)    
    
Basin Vars|	Hillslope Vars|	Zone Vars|	Patch Vars|	Stratum Vars|
|-------------|----------------|-------------|-------------|----------------|
x|	x|	x|	x|	default_ID
y|	y|	y|	y|	cover_fraction
z|	z|	z|	z|	gap_fraction
default_ID|	default_ID|	default_ID|	soil_default_ID|	root_depth
latitude|	base_flow|	a_area|	landuse_default_ID|	snow_stored|
n_basestations|	n_basestations|	slope|	a_area|	rain_stored|
|||aspect|	slope|	cs_pool|
|||isohyet|	wetness_index|	cs_leafc|
|||east_horizon|	Ksat_vertical|	cs_dead_leafc
|||west_horizon|	m|	cs_leafc_store
|||n_basestations|	unsat_storage|	cs_leafc_transfer
|||base_station_ID|	sat_deficit|	cs_live_stemc
||||snowpack_water_equivalent_depth|	cs_live_stemc_store
||||snowpack_water_depth|	cs_live_steamc_transfer
||||snowpack_T|	cs_dead_stem
||||snowpack_energy_deficit|	cs_dead_stemc_store
||||rain_stored|	cs_dead_stemc_transer
||||litter_cs.litr1c|	cs_live_crootc
||||litter_ns.litr1n|	cs_live_crootc_store
||||litter_cs.litr2c|	cs_live_crootc_transfer
||||litter_cs.litr3c|	cs_dead_crootc
||||litter_cs.litr4c|	cs_dead_crootc_store
||||soil_cs.soils1c|	cs_dead_crootc_transfer
||||soil_ns.sminn|	cs_frootc
||||soil_ns.nitrate|	cs_frootc_store
||||soil_cs.soils2c|	cs_frootc_transfer
||||soils_cs.soil3c|	cs_cwdc
||||soil_cs.soil4c|	epv.prev_leafcalloc
||||n_basestations|	ns_pool
|||||ns_leafn
|||||ns_dead_leafn
|||||ns_leafn_store
|||||ns_leafn_transfer
|||||ns_live_stemn
|||||ns_live_stemn_store
|||||ns_live_stemn_transfer
|||||ns_dead_stem
|||||ns_dead_stemn_store
|||||ns_dead_stemn_transfer
|||||ns_live_crootn
|||||ns_live_crootn_store
|||||ns_live_crootn_transfer
|||||ns_dead_crootn
|||||ns_dead_crootn_store
|||||ns_dead_crootn_transfer
|||||ns_frootn
|||||ns_frootn_store
|||||ns_frootn_transfer
|||||ns_cwdn
|||||epv_wstress
|||||epv_min_fparabs
|||||epv_min_vwc
|||||n_basestations


### Functions available for use in worldfile creation 
   
Name|	Parameters|	Description    
|---------------|-----------------|---------------|
daver|	map|	Outputs the average integer value in map
aver|	map|	Outputs the average float value in map
spavg|	map|	Output the spherical average (float) in map
mode|	map|	Outputs the average float value in map
area||		Outputs the area
count|	map|	Outputs the number of categories in map
deqn|	multiply, add, map|	Outputs (average integer value in map ) * multiply + add
eqn|	multiply add map|	Outputs (average float value in map ) * multiply + add
dvalue|	integer_value|	Outputs integer_value
value|	float_value|	Outputs float_value