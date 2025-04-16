## Hillslope **OUTPUT FILTER** variables     
     
⚠️ hillslope variables can only be output at the basin level,  the _level_ name _hillslope_ is not recognized by an Output Filter, can only output hillslope variables with an Output Filter when [_level_](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering#there-are-three-parts-to-a-filter) name in the filter is set to basin    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    



* [Rules for Hillslope Output](#rules-for-hillslope-output)    
* [Yearly Hillslope Output](#yearly-hillslope-output)    
* [Monthly Hillslope Output](#monthly-hillslope-output)    
* [Daily Hillslope Output](#daily-hillslope-output)    
    * [Groundwater Substructure](#daily-hillslope-substructures)


***

### Rules for Hillslope Output    

* Hillslope variables can only be aggregated FROM the hillslope level to Basin level - but can not be output AT the Hillslope level.    
* If hillslope associated output variables are desired for a specific hillslope - you may want to run just the specific hillslope as a single basin (i.e. make a worldfile where just the hillslope of interest is used as the basin).    
    * (or use the [legacy/standard](https://github.com/RHESSys/RHESSys/wiki/Standard-(legacy)-output) output style just for hillslope output (-h on the command line) instead of using an output filter)    
* For hillslope variable output, the filter must be run for **Basin** output and any hillslope output variables must be preceeded by the prefix _hill._ (i.e. hill.streamflow_NO3) in the Basin filter variable list.    
    * This will output the streamflow_NO3 for all hillslopes collectively (i.e. the entire basin), but not for each individual hillslope in the basin.    
    * To generate hillslope variable output for each individual hillslope, each hillslope would have to be run as its own separate basin (i.e. if your basin has 5 hillslopes (aka subbasins defining the _hillslope level), then make a separate worldfile for each of the 5 hillslope (aka subbasin) areas, and run each separately with a Basin level output filter. For example:    
        * Make worldfiles for hillslope1, hillslope2, etc...    
        * Run hillslope1 with a Basin level output filter listing the variable hill.streamflow_NO3        
        * Run hillslope2 with a Basin level output filter listing the variable hill.streamflow_NO3    
        * etc... for each hillslope    
        * This would then give you the nitrate for each individual hillslope (aka subbasin)    

[Back to top](#hillslope-output-filter-variables)    

***


# Yearly Hillslope Output    

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|     
gw_Qout||
gw_storage||
num_threshold||
et||
streamflow||
length ||
denitrif||
DOC_loss||
DON_loss||
stream_NO3||
stream_NH4||
psn||    

[Back to top](#hillslope-output-filter-variables)    

# Monthly Hillslope Output    

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|  
snowpack||
et||
streamflow||
length ||
denitrif||
DOC_loss||
DON_loss||
stream_NO3||
stream_NH4||
psn||

[Back to top](#hillslope-output-filter-variables)    

# Daily Hillslope Output    
(can only output at the Basin level - must use _**hill.**_ before each variable below, i.e. _hill.base_flow_, in the Basin Filter variable list)    

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|         
x|                            meters|  
y|                            meters|  
z|                       meters|       
area|                    sq meters| 
riparian_area|           sq meters| 
slope|                   degrees| 
base_flow|               meters|               
hourly_base_flow|        meters|   
streamflow_NO3|          kgN/m2/day|           
streamflow_NH4|          kgN/m2/day|           
streamflow_DON|          kgN/m2/day|           
streamflow_DOC|          kgC/m2/day|           
hourly_streamflow_NO3|   kgN/m2/day|           
hourly_streamflow_NH4|   kgN/m2/day|           
hourly_streamflow_DON|   kgN/m2/day|           
hourly_streamflow_DOC|   kgN/m2/day| 

[Back to top](#hillslope-output-filter-variables)    

### Daily Hillslope Substructures    
The following variables require the substructure prefix as part of the variable name.    
For example, variables in the Groundwater Substructure require the prefix _**gw.**_ before the variable name, i.e. groundwater storage = gw.storage    
These variables must still include the _**hill.**_ prefix and be output at the Basin level. To output groundwater storage, the variable must be listed in the Basin level output filter variable list as hill.gw.storage    


Variable Name|Units|Description
|--------------------|---------------------------|-----------------|    
gw.storage      |  m (water)|
 gw.NO3  |  kgN/m2 |      
gw.NH4  |  kgN/m2 |      
gw.DOC  |  kgC/m2 |
gw.DON  |  kgN/m2 |
gw.Qout | m/m2/day|
gw.NO3out |        kgN/m2/day|
gw.NH4out |        kgN/m2/day|
gw.DONout |        kgN/m2/day|
gw.DOCout |        kgC/m2/day|
gw.hourly_Qout |   m/m2/day  |
gw.hourly_NO3out | kgN/m2/day|
gw.hourly_NH4out | kgN/m2/day|
gw.hourly_DONout | kgN/m2/day|
gw.hourly_DOCout | kgC/m2/day|
