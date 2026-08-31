<a name="top"></a>    
## Troubleshooting issue and challenges    

1. [Compiling RHESSys after Mac OS X upgrade](#compiling-rhessys-after-upgrading-mac-operating-system)    
1. [Reproject Dem](#reproject-dem-in-grass-gis)    
1. [Combine two adjacent maps, i.e. two DEM grids](#make-a-composite-raster-map-layer-from-two-or-more-adjacent-maps)    
1. [Understory/Overstory Modeling Issues](#modeling-with-an-overstory-and-understory)    


## Compiling RHESSys after upgrading Mac operating system    
#### Compiling RHESSys on Mac mini M1:    
1) Update: (if necessary)    
    a. Mac OS (if necessary)    
    b. xcode command line tools
  
1) Check if xcode is installed: `xcode-select -p`, error means no tools, if a path is returned it means it is installed    
    If needed, install xcode with:    
    `xcode-select --install`    
3) Install homebrew (if not already installed)    
    on terminal command line: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`    
    👉   IF on apple silicon, may need an extra step for adding homebrew to PATH:    
    `echo ‘eval "$(/opt/homebrew/bin/brew shellenv)"‘ >> /Users/[your_username]/.zprofile`    
    `eval "$(/opt/homebrew/bin/brew shellenv)"`    
    `brew --version `    
    `brew update`
4) Using homebrew, install packages: llvm (clang), libomp (LLVM's OpenMP runtime library), bison, flex, pkg-config, libbsd, glib, netcdf, libxml2    
    `brew install llvm libomp bison flex pkg-config libbsd glib netcdf libxml2`


#### Issues with compiling RHESSys after updating Mac operating system (i.e. to Ventura)    
on most recent versions of Mac Osx:    
* try reinstalling the command line tools `xcode-select --install`    
* you may also need to reinstall    
_clang_, _llvm_, and _glib_ _(libglib2.0-dev)_
(easiest method is with Homebrew)    

## Reproject DEM in GRASS GIS    
(You can watch a [youtube video](https://www.youtube.com/watch?v=Yv5XjSYUtBs) demonstrating the instructions below for reprojecting & patching 2 maps together)    


1.  Set up new GRASS dataset    
(GRASS GUI setup page differs from version to version, so some things could be slightly different than stated here, but process still same)    
* Start GRASS, create new location (Select GRASS Location column, click New button)        
* Window 'Define GRASS Database and Location Name':    
    * GIS Data=path where you want GRASSdataset to live    
    * Project=GRASSlocation_name (i.e. GRASShja_LatLong)    
    * Location Title: optional, can leave blank
    * Click Next    
* Window 'Choose method for creating a new location':
    * Read projection and datum terms from a georeferenced data file    
    * Click Next    
* Window 'Select georeferenced file':    
    * browse to directory/file (of the georeferenced file, i.e. DEM downloaded from USGS National Map)    
    * Click Next    
* Window 'Summary': click Finish    
* Window 'Import data?': choose either    
    * Yes - this will import the georeferenced file that the projection was read from         
    * No, follow step 2 & 3 to import map(s) and set region    
* Start GRASS session
 
2. Bring in the new map(s) i.e.:    
r.in.gdal input=file_name (or names, separated by a comma) output=map_name    
(If you have multiple maps that need to be combined ("stitched") together - see NOTE below under [Make a composite raster map layer from two or more adjacent maps](#make-a-composite-raster-map-layer-from-two-or-more-adjacent-maps)     

3. Set the region (or extend region to encompass area of another adjacent map)    
g.region raster=map_name(s)     
Display raster(s) in a monitor with d.rast button on Layer Manager    
Also, check the region settings with g.region -p     
Make sure matches the info you know it should be, lat/long etc....    

4. Generate a vector "box" map of the region:    
v.in.region output=vector_name    
(you can display with d.vect, but all you will see is a big grey box)    

5. Exit that GRASS dataset    

6. Restart GRASS and create a new location, go thru step 1 again, give it a new LOCATION name, i.e. GRASShja_UTM, and give it all the projection info that matches the projection you want, i.e. UTM, nad27 or nad83, etc..... answer all the questions, no changes at the define default region page, enter thru it, enter GRASS    
For example, on the 'Choose method for creating a new location' screen under Simple, choose 'Select EPSG code of spatial reference system',    
i.e. to set up the new location as NAD83/UTM zone 11N (Santa Barbara), the EPSG code is 26911.    

7. First thing you do in this new GRASS data set: v.proj    
Just type in the command and the interface will come up. For the following items, input as follows:    
    * Name of input vector map: vector_name    
    * Location containing input vector map: GRASShja_LatLong    
    * Mapset containing input vector map: PERMANENT    
    * Path to GRASS database of input location: /work.aikido/projects/hja  (or wherever GRASSlatlong lives)    
    * Name for output vector map: map_name_v    
    * enter, then check to make sure it is there with g.list vect    

8. Set the region to it:    
g.region vect=map_name_v    

9. Use r.proj to bring in the raster map, just type r.proj to bring up interface, enter as follows:    
    * Input raster map: map_name    
    * Location of input map: GRASShja_latlong    
    * Mapset of input map: PERMANENT    
    * Path to GRASS database of input location: /work.aikido/projects/hja    
    * Name for output raster map: map_name    
    * Interpolation method to use: nearest (or change if you think another is better)    
    * Resolution of output map: 10, 30, etc....    
    * run it, check to make sure it is there (g.list rast), display it.        

[Back to the top](#top)    

## Make a composite raster map layer from two or more adjacent maps    
"Stitch" together two adjacent DEM's - as in the case when two grid tiles must be downloaded from USGS The National Map to cover the area of the watershed you want to work on.    
In GRASS this can be done with r.patch.    
First though - ensure that the region boundaries encompass all of the data desired to be included in the composite map. Do this by setting the region to both maps, i.e.:
g.region raster=Map1,Map2    
Then use r.patch to combine the two maps:    
r.patch input=Map1,Map2 output=New_Composite_Map    

NOTE - when initially setting up a GRASS dataset using ONE of the maps as the georeferenced file to set the GRASS dataset projection & region - the region can be extended to accommodate the SECOND map when importing the second map with r.in.gdal by including the -e option (under the Region tab in the GUI). This will extend the region extents based on the new dataset (map) and also updates the default region if in the PERMANENT mapset.   
This will set the region to the extent of both maps - then r.patch can be used to 'stitch' them together.    

[Back to the top](#top)    

## Modeling with an overstory and understory    
### Problem: understory not growing    
Vegetation **other than grass or herbs** may not show productive growth when included as an understory, i.e. tree overstory with a shrub understory. Check ecological references, consult experts about the area, or actually visit the site to observe if the 'understory' vegetation is actually growing **_under_** the tree - or if it exists mostly in the gappy areas between the trees.    

_Strategies to try:_    
* If including an understory directly beneath the overstory, reduce the worldfile state variable values for cover fraction/gap fraction of the overstory vegetation (to allow light to reach the understory vegetation, i.e. if overstory cover fraction is 1 (100%), then the understory will be almost completely shaded).    
* Set model up with a Multi-scale routing aspatial patch structure (_patch families_), giving each vegetation a percent coverage of the patch rather than setting up an understory directly under an overstory - so vegetation of different heights are contained within the patch, but an overstory vegetation doesn't inhibit an understory vegetation's productivity. MSR allows hydrologic and fire interactions between patches in the family, but will allow each patch in the family (i.e. each vegetation type) to be effected by evaporative, shading, radiation exposure processes separately.      
    [About MSR](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing-(MSR))    
    [Set up and application of MSR](https://github.com/RHESSys/RHESSys/wiki/MSR-application)    
    Note - MSR still allows an understory to be placed under an overstory, as well as allow different vegetation types to coexist in the patch family. For example, Tree overstory with a direct grass understory in one patch of the family, coexisting with shrubs in a second patch of the family.


