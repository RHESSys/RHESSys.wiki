## Why archive?
Many journals (e.g. PLOS ONE) and funding agencies (e.g. NSF) are requiring that data and methods used in research be archived. As RHESSys users, we also want to preserve our work so that they can be used for future projects, whether for ourselves or by others. In the past, an individual user has generally maintained data and methods. Moving forward, we would like data and methods to be archived on public repositories. 

## What to save
* Worldfile (and Template?)   
* Flowtable (and text file of the maps used to make it?)   
* Definition file parameters           
* Climate Files    
* Observed Files
* RHESSys command line script   
* SHA ID (Secure Hash Algorithm) for the RHESSys version used (in a text file? or the link to the version?)   
* R dataset containing top calibration results and output used to make figures/tables, and the R code to produce the figures/tables (suggest using Rstudio as it is integrated with Github, and the data and the commands used can be saved in a package)    
* Maps used to create RHESSys input files (as ascii files), and projection/resolution information    
  * DEM
  * Basin
  * Hillslope
  * Zone
  * Patch
  * Canopy Strata
  * Slope/Aspect
  * East/West Horizons
  * Soil/Vegetation 
  * Roads
  * Landuse
  * Any other maps used in the creation of the worldfile/flowtable 
  * Important vector maps, i.e. gage and/or climate station locations       

Maps can be exported from GRASS with the r.out.ascii (rasters) and v.out.ascii (vectors) commands, i.e.:    
r.out.ascii input=dem30m output=dem30m.asc (export 30m DEM raster)    
r.out.ascii input=p.30m.h200.cl output=patch.asc (export the patch map)     
v.out.ascii input=clim_stations output=climstations.asc    

## Where to save    
Use a service such as Figshare or Zenodo to create your research data repository. You can upload your data to one of these services and then have a DOI assigned to it for publication purposes.    
Figshare and Zenodo are also integrated with Github - and Rstudio is also integrated with Github - so you may want to create your data repository on Github, then use the integration capabilities with Figshare or Zenodo to assign the DOI and make your data citable.

Example using Github and Zenodo:    
* Create a repository on Github.    
* Upload your data to the repository.    
* On Github, under your profile, click repositories tab.    
* Go to Zenodo, click Sign In, and log in with your Github account.    
* Authorize the application.    
* (I think I had to click the Sync Now button at the top of the page).    
* In Zenodo, toggle the button to the right of your repository name to ON.     
* In Github, go to your main page.    
* Click release (in the bar above the list of files).    
* Assign a version number and Create a New Release.    
* Publish Release.    
* In Zenodo, click Sync now to create a DOI.   

## Let's Keep Track!
Google doc? Wiki page?    
Once you have a DOI - please send the following information to Janet Choate at jsc.eco@gmail.com:    
Your Name    
DOI    
Watershed/Project Name    
Date of Archive    

## Look up a DOI online    
In an internet browser - type https://doi.org/ [followed by DOI Here]
