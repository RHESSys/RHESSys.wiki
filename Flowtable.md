### New Functionality
* Older Flowtables generated with the GRASS/RHESSys interface program CreateFlowpaths (i.e. cf10.0b3) can continue to be used with the MASTER version of RHESSys6.0, however, these older Flowtables are not compatible with the DEVELOP version RHESSys7.0.     
* In order to use develop version RHESSys7.0, you must first regenerate your flowtable with the RHESSysPreprocessing R package.    
* A flowtable generated with the MASTER version of the [RHESSysPreprocessing R package](https://github.com/RHESSys/RHESSys/wiki/Worldfile#rhessys-preprocessing-in-r) will need to be converted for use with RHESSys7.0 Develop version of the [RHESSysPreprocessing R package](https://github.com/RHESSys/RHESSys/wiki/Worldfile#rhessys-preprocessing-in-r). This can be done with the [convert_flowtable.R](https://github.com/RHESSys/RHESSys/wiki/Worldfile#these-functions-convert-the-flowtable) function found in the DEVELOP version of the RHESSysPreprocessing package.    

***


A **Flowtable** is used to describe the connectivity between patches and hillslopes.    
CreateFlownet.R or CREATE_FLOWPATHS (GRASS/RHESSys interface program) generate a table, called a _flowtable_, that can be used as input into RHESSys. A flowtable is a required input when the -r or explicit routing option has been selected.  
  
CREATE_FLOWPATHS generates the flow table from a set of images that describe the landscape partitioning, topology and soil characteristics of a basin. The partitioning images must correspond with the partitioning images used to generate the worldfile used as input into RHESSys (i.e. images used by GRASS2WORLD or RAIMEnt). At present, CREATE_FLOWPATHS assumes the world consists only of a single basin. From the partitioning images (rasters), CREATE_FLOWPATHS determines the set of irregularly shaped patches and a list of neighbours for each patch. It also assigns an effective gradient and transmissivity for each patch. This information is then used in RHESSys to model subsurface throughflow and overland flow routing. A brief overview of the routing model is given here.

Defines linkages between spatial units    
Denotes upslope and downslope neighbours for each patch    
Supports multiple flowpath routing    
Includes partitioning of flow to downslope neighbours    
Differentiates between patches which contain streams and upslope patches    
Defines flow network topology    
Created from GRASS rasters using a program called cf10.0b3    
Not required if TOPMODEL is used as lateral soil moisture redistribution option (I.e. no –r on the command line)

####Flow Table Format

|Patch ID|Zone ID|Hill ID| Centroid X|Centroid Y|Centroid Z|Accumulated Area*|Area*|Land type|Total Gamma|# of adjacent patches|
|-------|------|--------|----------|----------|----------|-----------------|-----|---------|-----------|-------|

Then for each adjacent patch: 
   
|Patch ID|Zone ID|Hill ID|Local Gamma|
|---------|-------|--------|---------|


And for road patches only - print ID of closest downslope stream patch:

Patch ID|	Zone ID|	Hill ID|	Road Width
|--------|----------|---------|---------|
 
****
Example of flowtable (just the first two occurring patches):    

    8517    
      14637  14637   1026  478.2  944.8  634.5   4.000000 4    0 0.830224    3    
               14383  14383   1026 0.18810701    
               14384  14384   1026 0.15157731    
               14638  14638   1026 0.66031569    
      14881  14881   1022  480.0  947.5  634.4   2.000000 2    0 0.500252    4    
               14638  14638   1026 0.02394164    
               14815  14815   1022 0.50820720    
               14639  14639   1026 0.14516242    
               14882  14882   1022 0.32268873    
      etc....    

The first line is the number of total patches (8517 in the above example).    
The second line lists a patch - the patch ID (14637), zone Id (14637), hill ID (1026), centroids X (478.2), Y (944.8), Z (634.5), Accumulated area (4.0), Area (4), Land type (0.0), Total Gamma (0.830224), and number of adjacent patches (3).    
The next three lines are give info for the 3 adjacent patches: the patch/zone/hill ID's, and the percent of water flowing into each of the three patches from patch 14637 (ie. patch 14383 receives ~ 19%, patch 14384 receives ~ 15%, and patch 14638 receives ~ 66%.

***
Rasters required to create flowtable with the cf10.0b3 GRASS command:
    
File Extension|Description|Type - GRASS raster
|-------------|------------|------------------|    
.dem|Digital Elevation Model|short integer    
.patch|Patch partitions|integer
.hill|Hilllslope partitions|integer
.zone|Zone partitions|integer
.stream|Stream network (1 or 0)|integer
.road|Road network (1 or 0)|integer
.slope|Slope Image in Degrees. Required with -sc flag|integer
.flna (optional)|Wetness Index Image Required with -fl or -fh flag|float
.sewer (optional)|Sewer network (1 or 0). Required with -sw flag|integer