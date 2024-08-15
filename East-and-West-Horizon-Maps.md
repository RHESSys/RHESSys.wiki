>⚠️ **By default, RHESSys expects horizon map input to be in GRASS GIS format.**    
ℹ️ GRASS gis command **r.horizon** computes raster maps measured counterclockwise with east=0, north=90 etc.    

>⚠️ **By default, the RHESSysPreprocess/world_gen.R function adjusts the orientation to clockwise with North=0, East=90, etc.**    
ℹ️ The world_gen.R function - called by the RHESSysPreprocess function - includes a _convert_aspect_ option which defaults to TRUE to tell Preprocessing if the input aspect map data should be converted from GRASS GIS format (CCW EAST==0) to the 'normal' format needed for RHESSys (CW Noth==0).

>⚠️ **If aspect/horizon maps are created in a GIS other than GRASS, must include the _convert_aspect=FALSE_ option in the RHESSysPreprocess command.**    

ℹ️ If the horizon maps contain negative values - RHESSys will interpret these as zero.

     




To make the East and West horizon maps (in degrees) in GRASS:   
 
**For GRASS 6.4**    
grass> r.horizon ‐d elevin=your_dem_map direction=0 horizon=east    
grass> r.horizon ‐d elevin=your_dem_map direction=180 horizon=west    
(these commands will produce 2 maps called **east_0 and west_0**)    

**For GRASS 7.0+**    
grass> r.horizon ‐d elevation=your_dem_map direction=0 output=east    
grass> r.horizon ‐d elevation=your_dem_map direction=180 output=west    
(these commands will produce 2 maps called **east_000 and west_180**)    

ℹ️ The above outputs the maps in degrees (-d option).    
RHESSys assumes horizon input is in radians - so must be converted from degrees.   
(later versions of GRASS, default output is in radians, you may want to adjust accordingly)         

RHESSys will need the sine of each of these maps (use applicable name for map generated from GRASS version used):    
grass> r.mapcalc 'east_horizon = sin(east_0 or east_000)'    
grass> r.mapcalc 'west_horizon = sin(west_0 or west_180)'    

Then multiply each map by 100 so not dealing with floating point:    
grass> r.mapcalc 'ehr.100 = east_horizon\*100'    
grass> r.mapcalc 'whr.100 = west_horizon\*100'    

Then use those maps to define your east/west horizon state variables in the
template before you make the worldfile.    

To include this spatial variation in the east and west horizons, you would set the
horizon state variables to these new maps as follows:    
east_horizon eqn 0.01 0.0 ehr.100    
west_horizon eqn 0.01 0.0 whr.100    

(Note: the reason we multiply the maps by 100 then use an equation that multiplies
the maps back by 100 is due to some issues with internal processing of floating
point maps during the G2W process.)