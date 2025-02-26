<a name="top"></a>
1. [How to set up a GRASS data set](#set-up-the-grass-data-set)      
1. [Import DEM](#import-the-dem)    
      [Reprojecting the DEM](https://github.com/RHESSys/RHESSys/wiki/Troubleshooting#reproject-dem-in-grass-gis)    
1. [Setting the region](#set-the-region)    
1. [Import Point Data](#import-ascii-vector-map-files-point-data)    
1. [Slope and Aspect](#generate-slope-and-aspect-maps)    
1. [East and West Horizons](https://github.com/RHESSys/RHESSys/wiki/East-and-West-Horizon-Maps)    
1. [Subbasin, Hillslope, Steams, Drainage direction, & Accumulation](#generate-subbasin-hillslope-drainage-direction-and-stream-maps)    
1. [Patches](#create-patch-map)    
     [Topographical](#topographical)    
     [Grid](#grid)    
     [Multiple Resolution](#multiple-resolution)    
     [Non Structural](#non-structural)    
1. [Watershed Basin](#define-a-watershed-boundary)    
1. [Multiple Base Station Map](#multiple-base-station-map)


### Set up the GRASS data set

1. Start GRASS 6.X (i.e. 6.2 – 6.4; NOT GRASS 7.0, incompatible at this time) 
Welcome interface GUI window should open

2. In the GIS Data Directory box: supply the path to where you want the GRASS data set to be stored. (This is usually the path to the directory where you are storing your project – i.e. the main project directory that also contains the subdiretories for worldfiles, flowtables, etc…)    
GRASS will create the GIS data set for you within the directory you specify (you do not need to make the GRASS dataset yourself – this process of setting up the GRASS data set will create the directory for you – you just need to tell GRASS where to do that); i.e. if you created a project directory called Tutorial that is located within a Projects directory on the hard drive, you would specify the path (for example) /HardDrive/Projects/Tutorial in the GIS Data Directory box.

Click the Location wizard button in order to define a new location.    
By convention, we usually name the location with the prefix GRASS in capital letters, appended by a name to identify the project, i.e. GRASShja would identify a GRASS dataset for the H.J. Andrews Forest, GRASSpond would identify a GRASS dataset for the Pond Branch watershed.    

3. Fill in the define new GRASS location windows:    
•	Define GRASS Database and Location Name window -in the Project Location box:  type in a name for the new GRASS dataset, i.e. GRASStutorial , (click Next>)    
•	Choose method for creating a new location window: choose - Select coordinate system parameters from a list    
•	You will need to have the projection info for the project you are setting up.    
Choose Projection window: choose - Projection code: UTM (next),     
Choose projection parameters window: choose the button for - Datum with associated ellopsoid, and type in the Projection Zone box: 10 (next),     
Specify geodetic datum window - Datum code box: choose - nad27 with clark66 (next),    
Select datum transformation window pop up: option 1 (next)    
A summary window will open, click Finish.    

4. Window ‘New GIS data directory’ will open telling you that the Location will be created in the directory you indicated, click OK.    
This returns you to the GRASS GUI interface window.    
Highlight the location (GRASStutorial) and the Accessible mapset (choose PERMANENT)    
(The PERMANENT mapset is automatically created for you when you create a new location)    
Click Start GRASS    

This should start an interface and open new windows:    
•	A terminal window (used for command line entries)    
(And depending on what programs you have installed on your computer, i.e. python, wish…)    

•	There will be two windows with the Python GRASS GUI:    
1.	GRASS GIS Layer Manager    
2.	Map Display    
(Python GUI: can be opened with GRASS command g.gui if windows don’t open automatically – see online help for available g.gui types if necessary, i.e.   
  
        G> g.gui gui=wxpython)    

•	There will be three windows with the Wish GIS manager interface:    
1.	GIS Manager    
2.	Map Display    
3.	Output    
(The wish GIS manager windows can also be opened by entering the command on the terminal command line: gis.m )    

GRASS commands can be given both via console (commands and options given in the terminal window by text command line), via the GRASS menu (selecting commands from the Menu to open the GUI entry window) or interactively (by typing a known command to open the GUI entry window for the command).     
NOTE: when using the GUI entry windows for commands, there may be multiple tabs in those windows that contain the required and optional fields you want to use – you may need to scroll down in the window to see all available options.    
Also, depending on which interface you are using (or version of GRASS) some of the tabs in the GUI windows may be named differently, or the entry fields may be located on a different tab. So you may have to look through tabs to find the fields/options you need.    
For most GRASS commands, the GUI interface window includes a tab for the manual, which can tell you more about the command. Or at the terminal command prompt, type man before the name of a command to see the user manual on that command, i.e. G> man r.in.ascii (end the manual and return to the command prompt by simply typing the character q.    

[Back to the top](#top)

##### In the following exercises, instructions are given to execute a GRASS command in three ways:    
**A.) Menu** - use the GUI to search for and open command entry windows  (useful when you don’t know the name of the command)    
(NOTE: to see the GRASS menu bar on MAC OS X, activate the GIS Manager window (click on it) and the Menu will appear at the top of the MAC computer screen – you will not see the menu bar when you are working in the terminal window, i.e. the terminal window is the chosen active window.    
On Windows, the GIS Manager should contain the menu bar within the top of the actual window)     
The Menu option to locate the command, the necessary tabs, and the entry fields are given.    

**B.) Interactive** - type a command on the terminal window command line to open the command entry window (useful when you know the name of the command but not all of the required & optional entries associated with it)    

**C.) Command line** - type a command and all of the required and optional entries directly on the terminal command line (useful when you are familiar with the command name and all the necessary entries associated with it)    

Only one method (A, B, C) is necessary to complete each task below – but try each of the different methods as you are working through the different tasks to familiarize yourself with the options.    

[Back to the top](#top)
    
### Create input maps for RHESSys spatial requirements    

#### Import the DEM    
[Instruction for reprojecting DEM if necessary](https://github.com/RHESSys/RHESSys/wiki/Troubleshooting#reproject-dem-in-grass-gis)        
(Choose one of the methods below – A, B, or C)    
**A. Menu** – click File/Import Raster Data/Ascii grid import, (this will bring up the r.in.ascii window)    
Required Tab: Name for output raster map=hjadem30m    
Optional Tab: ASCII raster file to be imported=hjadem.asc      
Optional Tab: String representing NULL value data cell=0 (scroll down window to find this field)    
Click run (you will see a message in the Output window telling you if there is an error or the    
action completed), close the r.in.ascii window.    
**B. Interactive** – type command at terminal prompt: r.in.ascii    
	Required tab – Name for output raster map=hjadem30m    
Optional tab – ASCII raster file to be imported=hjadem.asc    
and String representing NULL value data cell=0 (scroll down window to find this field)    
**C. Command line:**    

	  G> r.in.ascii input=hjadem.asc output=hjadem30m nv=0    

Note: to import other data formats - see import commands under the File menu; i.e. r.in.gdal to import many common raster formats, v.in.ogr to import common vector formats (i.e. ESRI shapefiles), r.in.arc to import ESRI grid ascii format, etc…)

#### List raster maps:
**A. Menu** - File/Manage Maps and Volumes/List: (this will bring up the g.list window)    
Check the box for rast, click run,    
look at the Output window, the new map hjadem30m will be listed under ‘raster files available in mapset <PERMANENT>’     
close the window to return the GRASS terminal window command prompt.    
**B. Interactive** - type command at GRASS terminal prompt: g.list    
Check the box for rast, click run, and see the available raster’s in the PERMANENT mapset listed in the command output window, close the window to return the terminal window command prompt.    
**C. Command line:**    

        G> g.list rast    
Output will be printed to terminal screen - raster files available in mapset <PERMANENT>:     
hjadem30m    

[Back to the top](#top)
		
### Set the Region:    
**A. Menu** – Settings/Set Region: (opens the g.region window)    
	Existing tab – Set region to match this raster map: hjadem30m    
**B. Interactive:** G> g.region    
	Existing tab - Set region to match this raster map: hjadem30m    
**C. Command line:**    

	G> g.region rast=hjadem30m    

#### Print region settings (after setting the region with any of the above methods)    
	G> g.region -p    
This will print the region/projection settings to the screen    

Display the DEM:    
Use the GIS Manager and Map Display windows (python interface recommended).    
See online help for more information about the GRASS user interface functions (buttons).     
(NOTE – in the python GRASS GIS Map Display, in the bottom right corner, you should have the ‘Render’ button clicked.)    

1.	Python interface: (may be opened with the GRASS command g.gui if necessary)    
In the Layer manager window, click the ‘Add raster map layer’ button (hover over the buttons to see the function of each); this will open the d.rast window.    
Fill in field: Name of Raster map to be displayed = hjadem30m, click ok    
Map will appear in the Map Display window (first two buttons in map display window are display map and re-render map when you need to redraw the display, i.e. new map is added)    

2.  Wish GIS manager: (may be opened with GRASS command gis.m if necessary)    
In the GIS manager, click ‘Add raster layer’ button (hover over the buttons to see the function of each); in the lower half of window the d.rast  fields will appear; click on the ‘base raster map to display’ button next to Base map, choose hjadem30m, click Ok.    
Activate the Map Display window by clicking on it; click the first button ‘Display active layers’     
(the second button is used to re-draw all layers, use to redraw display when a new map is added)    

3. Using command line and graphics display monitor (Only if necessary if the two options above do not work because the required programs are not installed on your computer. This option requires that X11 is installed):    
	G> d.mon start=x0   (this will open a monitor)    
	Click on the terminal window to reactivate it for use, type the command:    
	G> d.rast hjadem30m    

[Back to the top](#top)

#### Import additional ascii raster map files (these are for illustrative purposes only and are not real data):    
As in the above example importing the DEM: 
   
        G> r.in.ascii input=soils.asc output=soils nv=0    
        G> r.in.ascii input=veg.asc output=veg nv=0    

Import TIF data with r.in.gdal    
(i.e. to incorporate LANDSAT Tif data obtained from GloVis into GRASS - use the r.in.gdal program in GRASS to import the TIF files into your GRASS location.)


##### Display the maps (as in the above example displaying the DEM):    

        G> d.rast soils     

(Activate Layer Manager window – click ‘add raster map layer’ button;    
If using the Python interface and the Render button is checked in the lower right corner, the new map should automatically be displayed – if not then click the 2nd button ‘render map’ in the Map Display.    
If using the Wish interface, click on the Map Display window – and click the 2nd button ‘Redraw all layers’.    

[Back to the top](#top)

#### Import ascii vector map files (point data):    
a text file called gages.txt is provided that includes location coordinates and names for each gage    
**A. Menu** – File/Import Vector Data/ASCII points GRASS ASCII vector:    
Required tab: ASCII file to be imported=gages.txt    
Required tab (at bottom): Name for output vector map=gages    
Points tab, Number of column used as: x coord=2;  y coord=3;  category=1    
Run and close window    
**B. Interactive**: v.in.ascii    
Fill in tabs/fields as in option A.    
**C. Command line** (simply copy and paste into GRASS terminal window):    

        G> cat gages.txt | v.in.ascii out=gages x=2 y=3 cat=1 columns='cat int, x double precision, y double precision, name varchar(15)'    

##### Add labels to the gages vector:    
**A. Menu** – Vector/Develop Vector Map/Create labels:    
Options tab: Input vector=gages;  Attribute column=name (or str_1)    
Placement tab: Reference position=left    
**B. Interactive**: v.label    
As above    
**C. Command line:**     

        G> v.label map=gages column=name labels=lgages reference=left    

##### List vector maps:    
As with ‘List raster maps’ above, use the same method but request ‘vect’ instead of ‘rast’, i.e.:   
 
        G> g.list vect    

##### Display vector map with labels:    
In the Layer manager window, click the ‘Add vector map layer’ button (hover over the buttons to see the function of each); this will open the d.vect window.    
Required tab: Name of input vector map=gages    
Check the box for Display selected attribute based on ‘attrcol’    
Labels tab: Name of column to be displayed=name or str_1    

[Back to the top](#top)

### Generate slope and aspect maps:    
**A. Menu** – Raster/Terrain Analysis/Slope and Aspect (opens r.slope.aspect window)    
Required tab: Name of elevation raster map=hjadem30m    
Outputs tab: Name for output slope raster map=slope; Name for output aspect raster map=aspect    
Run and Close window    
**B. Interactive:** r.slope.aspect    
Fill in as above    
**C. Command Line:**    

        G> r.slope.aspect el=hjadem30m slope=slope aspect=aspect    

>⚠️  The aspect output raster map indicates the direction that slopes are facing - GRASS GIS computes this counterclockwise from East: east=0/360 degrees, north=90 degrees, west=180 degrees, south=270 degrees.     
By default, RHESSys expects aspect map input to be in this GRASS GIS format.    
Therefore, by default, the RHESSysPreprocess/world_gen.R function adjusts the orientation to clockwise from North, with North=0, East=90, etc.    
(The world_gen.R function - called by the RHESSysPreprocess function - includes a _convert_aspect_ option which defaults to TRUE to tell Preprocessing that the input aspect map data should be converted from the expected GRASS GIS format (CCW EAST==0) to the 'normal' format needed for RHESSys (CW Noth==0).)    

[Back to the top](#top)

### Generate east and west horizon maps (several steps):    
The **r.horizon** command can be found on the Menu under Raster/Terrain Analysis/Horizon Angle.    
If you wish to use the GUI, fill in the input/outputs/options on the various tabs with the info that follows, as in the command line below. (The abbreviated names for the input fields are to the right of each input field.)    
Required tab: eleven=hjadem30m    
Input_options tab: direction=0 or 180    
Output_options tab: horizon=east or west    

**Command line:**   

        G> r.horizon -d elevin=hjadem30m direction=0 horizon=east    
        G> r.horizon -d elevin=hjadem30m direction=180 horizon=west  
  
(these commands will produce 2 maps called east_0 and west_0 in your mapset)    

RHESSys will need the _sine_ of each of these maps:    

        G> r.mapcalc  'east_horizon = sin(east_0)'    
        G> r.mapcalc  'west_horizon = sin(west_0)'    

Then multiply each map by 100 to convert floating point map (the Grass2World GRASS/RHESSys interface program has difficulty dealing with floating point values in some calculations):    

        G> r.mapcalc 'ehr.100 = east_horizon*100'    
        G> r.mapcalc 'whr.100 = west_horizon*100'    

When you get to the point of editing the template to make the worldfile - these maps will be used to define your east/west horizon state variables as follows in the template before you make the worldfile.    
For example, to include spatial variation for the east and west horizons, you will set the template horizon state variables to these new maps as follows (you do not need to do this now, this is simply for explanation):    

        east_horizon    eqn 0.01 0.0 ehr.100    
        west_horizon    eqn 0.01 0.0 whr.100    

(Note: the reason we multiply the maps by 100 then use an equation that divides the maps back by 100 is due to some issues with internal processing of floating point maps during the G2W process.)     

[Back to the top](#top)

### Generate subbasin, hillslope, drainage direction, and stream maps:    
When creating these maps, you will set a ‘threshold’, which specifies the minimum size of an exterior watershed basin in cells and controls the level of detail in the hillslope and stream segment maps.    
By convention, we generally include the threshold value in the output name of the map for identification/documentation purposes. We use b for (sub)basins, h for hillslopes, and str for the stream map, each appended by .t#, i.e. b.t100, h.t100, str.t100.    

The **r.watershed** command can be found on the Menu under Raster/Hydrologic Modeling/Watershed Analysis. Tabs:    
Required: elevation=hjadem30m    
Input_options: threshold=# (user define number)    
Output_options: accumulation=acc, drainage=drain, basin=b.t#, stream=str.t#, half.basin=h.t#    

**Command line:**    
(names to the left of the equals sign are r.watershed parameters, names to the right of the equals sign are user supplied inputs and names for new output maps that will be created)   
 
        G> r.watershed t=1000 el=hjadem30m drain=drain acc=acc ba=b.t1000 ha=h.t1000 stream=str.t1000    

This will create 5 new maps in your mapset: acc (accumulation map), drain (drainage map),    
b.t# (subbasin map), h.t# (hillslope map), str.t# (stream network map).    
Note on naming convention: b.t# stands for (sub)basin map created at a threshold of #, likewise for h.t# (hillslope map at a certain threshold), and str.t# (stream network map at threshold X).    

View the new maps (rasters) in your mapset with:    

        G> g.list rast    

Display any of these raster maps using the ‘Add raster map layer’ (d.rast) button in the Layer Manager (as above with the DEM).      
Display the hillslopes (h.t1000) to see the detail of the hillslope map. You may want to rerun r.watershed with a different threshold (i.e. t=10000, ha=h.t10000) to see how threshold affects the detail.    
Display the streams (str.t1000) to see how fine the stream network is. This may be useful for verification if you have a map or data to compare to. (You may not be able to see the streams on top of the hillslopes. Turn the hillslopes off in the display by unchecking the box next to the hillslope map in the Layer Manager or remove the map). As with the hillslopes, you may want to create another stream map at a different threshold.    

Note (not required, but can be helpul for visual purposes): with regards to the stream map, each stream segment is assigned a different ID. When viewed in the display, each segment will be a different color.  For visual purposes, it is sometimes more useful to display the stream network in one continuous color, particularly for overlaying the stream network on other maps.  We often create a second stream map for this purpose:  
  
        G> r.mapcalc ‘streams1 = (str.t1000 > 0)*1’    

This will generate a new map where the entire stream network has a value/ID of one. To see the difference and usefulness, display the hillslope map with each of the stream maps (str.t1000 and streams1).  If necessary for visual purposes, change the color of the stream network map (streams1) with r.colors:  
  
        G> r.colors map=streams1 color=random  (see r.colors for other options)    

Create climate base station map (only if you have more than one climate station – not necessary if you are using just one climate station):    
Just a simple division of the watershed based on the midpoint in elevation between the two stations – just for illustrative purposes (for using more than one climate station). You may want to use a better strategy in a real case: 
   
        G> r.mapcalc ‘base.stations = (hjadem30m < 879)*101 + (hjadem30m >= 879)*102’    

This will create a new map called base.station in your mapset, which has an ID of 101 assigned to all areas below an elevation of 879, and an ID of 102 assigned to all areas at or above an elevation of 879. These ID’s will correspond to the ID’s used in the climate base station files to tell RHESSys which climate files to apply to which areas.    

[Back to the top](#top)

## Create patch map    
Four methods for creating patch maps are given here (Topographical, Grid, Multiple Resolution, Aspatial). You can come up with your own strategy to create a patch map, these are examples designed to expose you to some of the approaches and commands that can be used to create the patch spatial unit. 
Please keep naming convention in mind – all patch maps should start with the prefix p, appended by a name that identifies something about it, i.e. resolution at 30m, or based on a 30m grid, etc…    
The GRASS manual or online help can tell you more about any of the GRASS commands.     

### Approaches - some examples of how to create patch maps    

#### _Method 1_    
#### Topographical    

(You will need to know the max ID value for the hillslope map and the DEM; find this information with:    

        G> r.info h.t1000	G> r.info hjadem30m    

You want each of these maps to have a unique range of values – no overlap between the ranges – so when they are added together there won’t be duplicates of the same value, which would cause issues with the resultant ID’s in the map. To avoid common values, one of the maps should be multiplied by the maximum of the other.   
  
        G> r.mapcalc ‘p.30m = (hjadem30m * 127) + h.t1000’    
        G> r.clump input=p.30m output=p.30m.cl    

Then you end up with a new patch map named p.30m.cl    

#### _Method 2_    
#### Grid    

	G> r.random.cells output=grid30m distance=0    
	G> r.mapcalc ‘p.g30.h1000 = (grid30m  * 127) + h.t1000’    
	G> r.clump input=p.g30.h1000 output=p.g30.h1000.cl    

New patch map p.g30.h1000.cl    

#### _Method 3_    
#### Multiple resolution   

Example here is for a 'natural' riparian area, i.e. based on the topography and areas that would naturally be 'wetter', rather than a fixed riparian area based on distance from the stream on both sides    
(requires making additional interim maps)    
	Example: riparian area set to 30m patches, upland area set to 90m patches 
   
•	Aggregate the DEM up to 90 meters and save as a new map:    

        G> g.region rast=hjadem30m res=90    
        G> r.mapcalc ‘hjadem90m = hjadem30m’    
        G> g.region rast=hjadem30m  (reset the region back to 30m)  
   
•	Create a topographic wetness index map:    

        G> r.topidx input=hjadem30m output=lna 
   
Display the lna map & legend to determine the value to use for designating riparian areas (also, look for any null areas, areas of missing data – also use r.stats to see if there are any null values, i.e. G> r.stats lna, see if an asterick * is listed, this means there are null values). 
   
        G> r.fillnulls input=lna output=lna.fill  
  
Get information on the map with G> r.info lna.fill   
  
        G> r.mapcalc ‘lna.int = round(lna.fill)’   (round the map to make it integer)     
 
See how the range now differs with G> r.info lna.int    

•	Create the riparian map:    

        G> r.mapcalc ‘riparian = lna.int > 7.5’   
   
Display the riparian map – you may want to try different threshold numbers to see how it changes the designation of the riparian area.    

•	Create the multi-res patch map:   
 
        G> r.mapcalc ‘p.rip30.up90 = (riparian == 1)*(hjadem30m*127) + (riparian < 1)* (hjadem90m*633) + h.t1000’    
        G> r.clump input=p.rip30.up90 output=p.rip30.up90.cl    

Display the new patch map.    
New patch map p.rip30.up90.cl    

#### _Method 4_    
#### Non Structural       

	G> r.mapcalc ‘p.lna.h1000 = (lna.int*127) + h.t1000’    
  
New patch map p.lna.h1000    

View the differences between these strategies.  Open additional monitors (GIS manager window:  start new display button) and display a patch map in each of the monitors.      

[Back to the top](#top)

#### Create ‘road’ map:    
This model does not have any roads, however, we still need a representative road map that has no roads. So - simply create a ‘zero’ map - a map of the area with just 0 values (need zero's - not null's): 
   
        G> r.mapcalc ‘zero = (hjadem30m > 0)*0’    

List all rasters in mapset:    

        G> g.list rast    

Now that the ‘base’ maps have been created for the full extent of the area, now turn your attention to working with just a selection of the area, i.e. a watershed basin that falls within the full extent.  You may want to create a new mapset to contain any maps you will create with regards to the area subset (watershed basin).    
(The following mapset commands are not required – but are useful so are included here for reference. Note that there are two slightly different commands: g.mapset and g.mapsets).     
If you want to continue working in the PERMANENT mapset and do not want to add an additional mapset or switch between mapsets – skip to defining a watershed boundary below.    

To create a new mapset:  
  
        G> g.mapset –c mapset=hja    

List all available mapsets: 
   
        G> g.mapsets -l    

Print the current mapset search path (lists the order in which accessible mapsets will be accessed by GRASS programs searching for data files):
    
        G> g.mapsets -p    
 
Add mapsets to the search path for use:
    
         G> g.mapsets addmapset=hja    

To switch the current mapset search path (i.e. designate a different mapset as the active working mapset):    

         G> g.mapset mapset=mapset_name   
 
For example:    

         G> g.mapset mapset=hja (to make hja the active mapset)    
         G> g.mapset mapset=PERMANENT (to make PERMANENT the active mapset)    

To clear all maps in the display, use the ‘erase display’ button in the Map Display window, or remove maps from the layer tree in the Layer Manager.    

[Back to the top](#top)

### Define a watershed boundary:    
To define the watershed boundary associated with a particular outlet, you will need to identify the Easting (E) and Northing (N) of a point on the stream network.    

Display the stream map (Layer Manager, Add raster map layer)    
Display the gages on top of the streams (Layer Manager, Add vector map layer, also use the vector labels overlay as in the previous ‘Display vector map with labels’ example above)    

Zoom in on the Lookout Creek gage (also labeled as point number 11 if queried, furthest point in the bottom left corner of the display)     

You want to find the E and N coordinates for an outlet that falls ON the stream network in order to delineate the boundary of all area draining to that point.  However, the gages may not fall exactly on the stream network, so you may need to adjust where you choose your E and N coordinates so the point you choose falls on the stream network as close to the gage as possible.    

Make sure the streams map is highlighted in the Map Layers window of the Layer Manager.    
Use the Map Display query button – click the ‘Query raster/vector maps’ button.    
Click a point on the stream network close to the gage.    

The easting and northing coordinates will be printed to the Layer Manager output screen (in the Command console).
Use the E and N values to define the watershed basin and display it:

        G> r.water.outlet dr=drain basin=hjabasin e=xxxx n=xxxx
        G> d.rast hjabasin 

##### For statistics on this map:

        G> r.report map=hjabasin units=h,a  (HJA is 15800 acres, 6400 hectares)
(for square miles, units=mi) (see manual for info on other units of measurement)
This can be useful to compare the size of your model basin to actual basin measurements, to verify you are getting the right area.

Set a MASK (to limit operations to just the area you want to work with):

        G> g.copy rast=hjabasin,MASK

Now display a map – try the DEM. You should only see the DEM within the boundary of the basin MASK.

##### To Remove GRASS maps:
Menu – File/Mangage Maps and Volumes/ Delete
Command line:

        G> g.remove rast=xxx,xxx,xxx

command line will print results to terminal window, gis manager will show command info in top bar and result of action in window. 


Manage NULL values:
You may need to manage NULL values of a raster map for some functions.
To perform some functions, it is necessary to set the NULL values to 0.
To set the null value to 0:

        G> r.null map=hjabasin null=0

It may be useful to set no data areas to NULL (*) for visual purposes, useful for overlaying maps, so you can see the underlying map.

        G> r.null map=hjabain setnull=0    


### Multiple base station map
To create a base station map with thiessen polygons:    

1) You must have a vector map of the base station points in GRASS.     
You can create this vector as follows:     
Create a text file (i.e. basetations.txt) that contains an assigned ID (category), the coordinates of each base station (in this example - the easting and northing are listed), and the name of each base station (each item separated by the ( | ) pipe character, i.e.:     
101|576756|4904089|Belnap     
102|584123|4920733|Santiam     
103|560023|4895998|CS2met     

2) Then read the text file into GRASS as follows:     

        G> cat basetations.txt | v.in.ascii out=BaseStations x=2 y=3 cat=1  columns='cat int, x double precision, y double precision, name  varchar(15)'     

3) Use the GRASS command v.voronoi to create the thiessen polygons:     

        G> v.voronoi input=BaseStations output=BaseStationAreas     

4) Convert the vector to a raster:     

        G> v.to.rast input=BaseStationAreas output=base.stations use=cat     

5) Then use the base.stations raster as the map to define the state variable **base_station_ID** under the  _zone level_ in the template/worldfile i.e.:     

a) export the base.station raster as a geotiff with r.out.gdal:    

        r.out.gdal input=base.stations output=base_stations.tif    

b) in the template:    

        base_station_ID  mode  base_stations.tif     

Note: make sure the numbers assigned to the spatial areas match the default_ID numbers in your base_station_files (i.e. if your areas are categorized as 101, 102, and 103, make sure these are the corresponding ID’s used in the base_station files).    

Note: each base_station must be listed in the header, i.e. if you have 3 base station files (with default ID's that correspond to the ID's used in the raster):    

3    
../clim/station101_base    
../clim/station102_base    
../clim/station103_base    





