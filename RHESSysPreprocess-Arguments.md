### RHESSysPreprocess Arguments

|Argument|Description|Additional Information|Include|
|---------|---------------------------|-----------------------|---------------|
**template**|Template file used to generate worldfile for RHESSys| Generic structure is: <state variable> <operator> <value/map>. Levels are defined by lines led by "_", structured <levelname> <map> <count>. Whitespace and tabs are ignored. Maps referred to must be supplied by your chosen method of data input(raster), set using the "type" argument|always    
**name**|The base name (and potentially, path as well) to be used for your output files| This will create a world file called "<name>.world", and a flow table called "<name>.flow" |always   
**type**|Input file type to be used. Default is raster, set argument to raster| "Raster" type will use rasters in GeoTiff or equivalent format (see Raster package), with file names matching those indicated in the template. ASCII is supported, but 0's cannot be used as values for data|always    
**typepars**|path to the directory/folder containing the raster files that are referenced by the template||always    
**streams**|Streams map to be used in building the flowtable|Only the name of the stream map needs to be used - it will look for this map in the directory set in the typepars argument |always   
overwrite|Overwrite existing worldfile|FALSE is default and prompts a menu if worldfile already exists|if needed    
header|TRUE/FALSE flag for the creation of a header file|Will inherit the same name (and output location) as "name" argument, but appended by the ".hdr" suffix|optional - if using RHESSysIOinR tools to generate header, then argument not needed. If running RHESSys on terminal command line, then may want to use this argument        
**asprules**|The path and filename to the rules file|Using this argument enables aspatial patches|When MSR will be used        
parallel|TRUE/FALSE flag to build a flowtable for use in the hilllslope parallelized version of RHESSys| Console may output warnings of automated actions taken to make hillslope parallelization possible, or errors indicating fatal problems in hillslope parallelization|when running simulations in parallel across systems    
roads|Roads map|an optional input for flowtable creation|when incorporating roads    
impervious|Impervious map|an optional input for flowtable creation|when needed    
roofs|Roofs map|an optional input for flowtable creation|when needed    
meta|TRUE/FALSE flag for the creation of a metadata file|Still in dev|when available    
unique_strata_ID|Takes input map or value for canopy strata ID and appends either a 1 or 2 depending on which canopy it is|Defaults to TRUE|no need to include argument, should use default TRUE    
seq_patch_IDs|TRUE/FALSE|should patch map IDs be overwritten with sequential integers|    
output_patch_map|TRUE/FALSE|should the new patch map with sequential IDs be output to file|
fire_grid_out|TRUE/FALSE|should the writefire_grids headerless ascii grid outputs of DEM, patch, zone, and hillslope be output. An additional fire grid info file will be created specifying the ncol/nrow and other header info. Will use the input name as the base prefix for the grid files|if needed
make_stream|The maximum distance (cell lengths) away from an existing stream that a patch can be automatically coerced to be a stream. Setting to TRUE will include patches at any distance|This is needed for hillslope parallelization, as all hillslopes must have an outlet stream patch. Default is 4|when running simulations in parallel across systems    
skip_hillslope_check|TRUE/FALSE to skip the recursive check for segmented hillslopes|Segmented hillslopes will break the routing, but the recursive check can trigger various recursion protections when hillslopes are large|when hillslopes are large    
convert_aspect|TRUE/FALSE if the input aspect map data should be converted from GRASS GIS format (CCW EAST==0) to the 'normal' format needed for RHESSys (CW Noth==0)| Defaults to TRUE|By default, RHESSys expects aspect map input to be in GRASS GIS format. If aspect/horizon maps are created in a GIS other than GRASS, must include the convert_aspect=FALSE option in the RHESSysPreprocess command.
wrapper|internal argument to track if being run as all-in-one| |