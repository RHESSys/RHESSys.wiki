<a name="top"></a>    
To run RHESSys, at minimum you will need a DEM (to generate the necessary spatial inputs) and meteorologic input data (precipitation & minimum/maximum daily temperature).    
Additional spatial data (i.e. land cover/land use, soils), observational input data (i.e. other meteorologic data such as wind speed, humidity, radiation, vpd, or landuse data such as fertilizer or irrigation inputs), behavioral data (i.e. vegetation and soil characteristics), and observational evaluation data (i.e. streamflow, flux tower data) is advantageous.      

Below are potential sources to find data:    


1. [DEM](#dem)    
1. [Climate Data](#climate-data)    
1. [Soils](#soil-data)    
1. [Landcover](#landcover)    
1. [Water (Streamflow)](#water-streamflow-data)


## DEM    
**_USGS - The National Map_**  
[Download Data & Maps from The National Map](https://apps.nationalmap.gov/downloader/)    
[The National Map Dataset Information](https://apps.nationalmap.gov/datasets/)        
* 10 meter (1/3 arc second)  
* 30 meter (1 arc second)


## Climate Data      

**_National Oceanic and Atmospheric Administration_** [NOAA NCEI](https://www.ncei.noaa.gov/cdo-web/datasets)    
National Centers for Environmental Information     
   
**_Climate change geospatial data tool for California_** [Cal-Adapt](https://cal-adapt.org/)    
Discover and access climate data for California from the state's scientific and research community hosted on Cal-Adapt    
    

[Back to the top](#top)    



## Soil Data    

**_Polaris_** [XPolaris](https://github.com/lhmrosso/XPolaris)    
Use the XPolaris R package to download soil data within the United States    
    

**_Web Soil Survey_** [WSS](https://websoilsurvey.nrcs.usda.gov/app/)    
The Web Soil Survey (WSS) is a web-based soil survey developed and operated by the USDA—NRCS (Natural Resources Conservation Services), providing information about the inherent characteristics of the native soil types (or series) at a specific location.    
[Links for the following datasets](https://data.nal.usda.gov/dataset/natural-resources-conservation-service-web-soil-survey): WSS, SoilWeb, gNATSGO, STATSGO2, SSURGO

Some [instructions](http://wiki-snow.eri.ucsb.edu/index.php/STATSGO2-soil_data) for working with STATSGO2-soil data    

[Back to the top](#top)    

## Landcover

**_Plant Trait Database_** [(TRY)](https://www.try-db.org/TryWeb/Home.php)    
Provides unprecedented coverage of plant morphological, anatomical, physiological, biochemical, and phenological characteristics.    
  

**_USFS Forest Inventory and Analysis Database_** [rFIA](https://rfia.netlify.app/)    
An R(Rstudio) package to more easily access & use USFS Forest Inventory & Analysis (FIA) database    
  
**_Global Visualization Viewer_** [GloVis](https://glovis.usgs.gov/)    
The Global Visualization Viewer (GloVis) is an online tool developed by the United States Geological Survey (USGS) that provides access to a wide range of Earth observation data - including: Satellite Imagery, Aerial Photography, Elevation Data, Land Cover and Vegetation Data, Climate and Environmental Data    

     
Landsat imagery can be downloaded using the USGS GloVis website    
(If using GRASS GIS, to incorporate LANDSAT data into GRASS - use the r.in.gdal program in GRASS to import the TIF files into your GRASS location.)

Generating LAI maps from LANDSAT DATA - coming soon.....    

[Back to the top](#top)   

## Water (Streamflow Data)    
**_National Water Information System_** [USGS NWIS](https://waterdata.usgs.gov/nwis)    
The USGS NWIS (National Water Information System) is a comprehensive database and web portal maintained by the United States Geological Survey (USGS) that provides access to a wide range of water-related data for rivers, streams, lakes, groundwater, and water quality across the United States.    
The USGS NWIS database contains information on various aspects of water resources, including: Streamflow data, Groundwater data, Water quality data, Water use data, Water well data    

**_Santa Barbara Coastal Long Term Ecological Research_** [SBC LTER](https://sbclter.msi.ucsb.edu/)    
The SBC LTER is based at UCSB's Marine Science Institute and is part of the NSF LTER Network    
[Back to the top](#top)   