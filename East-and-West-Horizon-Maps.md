

ℹ️ RHESSys assumes horizon input is in radians - so slope and aspect must be converted from degrees    

To make the East and West horizon maps in GRASS:   
 
**For GRASS 6.4**    
grass> r.horizon ‐d elevin=your_dem_map direction=0 horizon=east    
grass> r.horizon ‐d elevin=your_dem_map direction=180 horizon=west    
(these commands will produce 2 maps called **east_0 and west_0**)    

**For GRASS 7.0+**    
grass> r.horizon ‐d elevation=your_dem_map direction=0 output=east    
grass> r.horizon ‐d elevation=your_dem_map direction=180 output=west    
(these commands will produce 2 maps called **east_000 and west_180**)  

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