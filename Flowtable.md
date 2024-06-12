## Flowtable
1. [New Functionality](#new-functionality)    
2. [Description](#description)    
3. [Generate](#generate)    
4. [Flowtable Format](#flowtable-format)    
     * [Hillslope Parallelized](#hillslope-parallelized-format)    
     * [Non-parallelized](#non-parallelized-flowtable-format)    
5. [Old Method](#old-method)    


### New Functionality
* Older Flowtables generated with the GRASS/RHESSys interface program CreateFlowpaths (i.e. cf10.0b3) can continue to be used with the MASTER version of RHESSys6.0, however, these older Flowtables are not compatible with RHESSys7.0 and above.     
* In order to use RHESSys7.0, you must first regenerate or convert your flowtable.    
* Flowtables generated with the CF (create flowpaths, i.e. cf10.0b3) GRASS/RHESSys interface program are not compatible with the RHESSys 7.0 and above - a new flowtable must be generated with CreateFlownet.R (replaces cf10.0b3) ([RHESSysPreprocessing package](https://github.com/RHESSys/RHESSysPreprocessing), or the older flowtable must be converted with [convert_flowtable.R](https://github.com/RHESSys/RHESSys/wiki/Worldfile#these-functions-convert-the-flowtable) function in the RHESSysPreprocessing.R package.    
* starting with rhessys7.0 - we now use a sub-basin map rather than a hillslope map to define the __hillslope_ level in the template/worldfile. For example (following our established tradition of defining sub-basins & hillslopes (which is just the two sides of the sub-basin) in GRASS GIS - our procedure has been to use r.watershed to create a sub-basin map (i.e. b.t1000) and a hillslope map (i.e. h.t1000), and then to use that hillslope map (i.e. h.t1000) to define the __hillslope level in the template. With the advent of rhessys7.0, users should now use the sub-basin (i.e. b.t1000) map to define the __hillslope_ level - so it is compatible with the newer method of routing water).    
* To run rhessys in [parallel](https://github.com/RHESSys/RHESSys/wiki/Parallelization) - you must use rhessys7.0 version, and the new hillslope parallelized flowtable format (generate with  RHESSysPreprocessing package CreateFlownet.R function or convert old flowtable with convert_flowtable.R)
***
[Back to top](#flowtable)    

### Description     
A **Flowtable** is used to describe the connectivity between patches and hillslopes.    
RHESSysPreprocess() or CreateFlownet() (or CREATE_FLOWPATHS - old GRASS/RHESSys interface program - no longer supported) generate a table, called a _flowtable_, that can be used as input into RHESSys. A flowtable is a required input when the **-r** (invokes explicit routing) option is included on the RHESSys command line.  
  
RHESSysPreprocessing R package functions RHESSysPreprocess() or CreateFlownet() generate the flow table from a set of images (rasters) that describe the landscape partitioning, topology and soil characteristics of a basin. The partitioning rasters must correspond with the partitioning rasters used to generate the worldfile used as input into RHESSys (i.e. rasters  used by RHESSysPreprocess/world_gen, or old g2w). At present, worldfile/flowtable generation assumes the world consists only of a single basin. From the partitioning images (rasters), RHESSysPreprocess/CreateFlownet determines the set of irregularly shaped patches and a list of neighbors for each patch. It also assigns an effective gradient and transmissivity for each patch. This information is then used in RHESSys to model subsurface throughflow and overland flow routing. A brief overview of the routing model is given here.

* Defines linkages between spatial units    
* Denotes upslope and downslope neighbours for each patch    
* Supports multiple flowpath routing    
* Includes partitioning of flow to downslope neighbours    
* Differentiates between patches which contain streams and upslope patches    
* Defines flow network topology    
* Created from GRASS rasters using a program called cf10.0b3    
* Not required if TOPMODEL is used as lateral soil moisture redistribution option (I.e. no –r on the command line)  

[Back to top](#flowtable)

### Generate
To generate the flowtable, RHESSysPreprocess() refers to the rasters listed in the template used to make the associated worldfile - additionally, the stream raster must be given with the argument streams=XXXX (i.e. streams=streams1000.tif) in the run_RHESSysPreprocess.R script. The RHESSysPreprocess() command will look for the stream raster image in directory that the typepars= argument is set to in the run_RHESSysPreprocess.R script.

[Back to top](#flowtable)

### Flowtable Format     
#### Hillslope Parallelized Format

|Number of Hillslopes|
|--------------------|    

|Hill ID|Number of patches in that hillslope|
|-------|-----------------------------------|

|Patch ID|Zone ID|Hill ID| Centroid X|Centroid Y|Centroid Z|Accumulated Area*|Area*|[Land type](#land-type-id)|Total Gamma|# of adjacent patches|
|-------|------|--------|----------|----------|----------|-----------------|-----|---------|-----------|-------|

Then for each adjacent patch: 
   
|Patch ID|Zone ID|Hill ID|% water inflow|
|---------|-------|--------|---------|


And for road patches only - print ID of closest downslope stream patch:

Patch ID|	Zone ID|	Hill ID|	Road Width
|--------|----------|---------|---------|
 
****
Example of **hillslope parallelized flowtable** format (just the first two occurring patches)    
(hillslope parallelized is the default format for flowtables generated with RHESSysPreprocessing R package):    

    36    
    6178    2800    
      1132301 11323 6178 75 82 926 449.9266 449.9266 0 475.3544 6     
          1132201 11322 6178 0.2963953    
          1132202 11322 6178 0.2963953    
          1163001 11630 6178 0.04058726    
          1163002 11630 6178 0.04058726    
          1163101 11631 6178 0.1630174    
          1163102 11631 6178 0.1630174    
      1132302 11323 6178 75 82 926 449.9266 449.9266 0 475.3544 6    
          1132201 11322 6178 0.2963953    
          1132202 11322 6178 0.2963953    
          1163001 11630 6178 0.04058726    
          1163002 11630 6178 0.04058726    
          1163101 11631 6178 0.1630174    
          1163102 11631 6178 0.1630174        
      etc....    

The first line is the total number of hillslopes (36 in above example).    
The second line is the first hillslope_ID and the number of patches in that hillslope (hillslope ID 6178 with 2800 patches in above example).    
The third line lists a patch - the patch ID (1132301), zone Id (11322), hill ID (6178), centroids X (75), Y (82), Z (926), Accumulated area (449.9266), Area (449.9266), [Land type](#land-type)(0, i.e. land), Total Gamma (475.3544), and number of adjacent patches (6).    
The next six lines give info for the 6 adjacent patches: the patch/zone/hill ID's, and the percent of water flowing into each of the six patches from patch 1132301 (ie. patches 1132201/1132202 receive ~ 30% each, patches 1163001/1163002 receive ~ 4% each, and patch 1163101/1163102 receive ~ 16% each.    
After all patches are listed for the first hillslope, the next hillslope ID is listed with its associated patch information.

##### Land type ID:     
0 = land    
1 = stream    
2 = road    

##### Single patch/patch family flowtable    
Note: If running a SINGLE patch/patch family worldfile/flowtable - then the patch (or each patch in the **patch family**) should be treated as a stream patch in the flowtable. In this case, set the land type to 1 and the # of adjacent patches to 0 in the single patch/patch family flowtable.     
As an example (Format for a MSR flowtable) 1 SINGLE PATCH FAMILY containing 2 patches, that resides in the hilllsope #342:    

   ![SinglePatchFlowtable2](https://github.com/RHESSys/RHESSys/assets/3721146/02c70921-9cdc-4ca3-b80d-a7982eda36d9)



[Back to top](#flowtable)
***
#### Non-parallelized flowtable format     

|Number of Patches|
|--------------------|    

|Patch ID|Zone ID|Hill ID| Centroid X|Centroid Y|Centroid Z|Accumulated Area*|Area*|[Land type](#land-type-id)|Total Gamma|# of adjacent patches|
|-------|------|--------|----------|----------|----------|-----------------|-----|---------|-----------|-------|

Then for each adjacent patch: 
   
|Patch ID|Zone ID|Hill ID|% water inflow|
|---------|-------|--------|---------|


And for road patches only - print ID of closest downslope stream patch:

Patch ID|	Zone ID|	Hill ID|	Road Width
|--------|----------|---------|---------|

**Example NON-parallelized flowtable format**   

     6095        
       26701  26701    641   95.0  203.0 1258.0   1.000000 1    0 308.831177    5    
                26700  26700    642 0.11666667    
                26702  26702    641 0.06666667    
                26998  26998    642 0.30000001    
                26999  26999    641 0.26666668    
                27000  27000    641 0.25000000    
       31670  31670    642  112.0  195.0 1256.0   1.000000 1    0 148.886200    3    
                31384  31384    642 0.52631581    
                31671  31671    642 0.26315790    
                31960  31960    642 0.21052632    


   


***
[Back to top](#flowtable)    
### Old Method   
(no longer supported)    

Rasters required to create flowtable with the old cf10.0b3 GRASS command (no longer supported):
    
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