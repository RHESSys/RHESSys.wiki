<a name="top"></a>    
To run RHESSys, at minimum you will need a DEM (to generate the necessary spatial inputs) and meteorologic input data (precipitation & minimum/maximum daily temperature).    
Additional spatial data (i.e. land cover/land use, soils), observational input data (i.e. other meteorologic data such as wind speed, humidity, radiation, vpd, or landuse data such as fertilizer or irrigation inputs), behavioral data (i.e. vegetation and soil characteristics), and observational evaluation data (i.e. streamflow, flux tower data) is advantageous.      


1. [DEM](#dem)    
1. [Climate Data](#climate-data)    
1. [Soils](#soil-data)    
1. [Landcover](#landcover)    


## DEM    
#### _USGS - The National Map_  
[Download Data & Maps from The National Map](https://apps.nationalmap.gov/downloader/)    
[The National Map Dataset Information](https://apps.nationalmap.gov/datasets/)        
* 10 meter (1/3 arc second)  
* 30 meter (1 arc second)


## Climate Data      

#### _National Oceanic and Atmospheric Administration_ [NOAA NCEI](https://www.ncei.noaa.gov/cdo-web/datasets)    
National Centers for Environmental Information     
   
#### _Climate change geospatial data tool for California_ [Cal-Adapt](https://cal-adapt.org/)    
Discover and access climate data for California from the state's scientific and research community hosted on Cal-Adapt    
    

[Back to the top](#top)    



## Soil Data    

#### _Polaris_ [XPolaris](https://github.com/lhmrosso/XPolaris)    
Use the XPolaris R package to download soil data within the United States    
    

#### _Web Soil Survey_ [WSS](https://websoilsurvey.nrcs.usda.gov/app/)    
The Web Soil Survey (WSS) is a web-based soil survey developed and operated by the USDA—NRCS (Natural Resources Conservation Services), providing information about the inherent characteristics of the native soil types (or series) at a specific location.    
[Links for the following datasets](https://data.nal.usda.gov/dataset/natural-resources-conservation-service-web-soil-survey): WSS, SoilWeb, gNATSGO, STATSGO2, SSURGO

[Some instructions for working with STATSGO2-soil data](http://wiki-snow.eri.ucsb.edu/index.php/STATSGO2-soil_data)    

[Back to the top](#top)    

## Landcover

#### _Plant Trait Database_ [(TRY)](https://www.try-db.org/TryWeb/Home.php)
Provides unprecedented coverage of plant morphological, anatomical, physiological, biochemical, and phenological characteristics.    
  

#### _USFS Forest Inventory and Analysis Database_ [rFIA](https://rfia.netlify.app/) 
An R(Rstudio) package to more easily access & use USFS Forest Inventory & Analysis (FIA) database    
  

#### _Incorporating LANDSAT data into GRASS_ [GloVis](https://glovis.usgs.gov/)    
Landsat imagery can be downloaded using the USGS GloVis website    
(If using GRASS GIS - use the r.in.gdal program in GRASS to import the TIF files into your GRASS location.)

Generating LAI maps from LANDSAT DATA - coming soon.....

