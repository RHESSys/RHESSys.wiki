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