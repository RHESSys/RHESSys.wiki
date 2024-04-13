## SubBasin (Hillslope) Output (available at basin level aggregation)   
## Hillslope output filter variables
   
:information_source:  The legacy name for this partition of the landscape hierarchy is called _hillslope_ ( **_hillslope** in the worldfile). As of RHESSys version 7.0 a sub-basin map - rather than a hillslope map - must be used to define the _hillslope level in the template/worldfile. See [New Fuctionality](https://github.com/RHESSys/RHESSys/wiki/Flowtable#new-functionality) regarding Flowtables for more information.

⚠️ Hillslope variables can only be aggregated FROM the hillslope level to Basin level - but can not be output AT the Hillslope level.    
If hillslope associated output variables are desired for a specific hillslope - you may want to run just the specific hillslope as a single basin (i.e. make a worldfile where just the hillslope of interest is used as the basin).    
For hillslope variable output, the filter must be run for basin output and variables must be preceeded by hill. (i.e. hill.streamflow_NO3)        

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
hillslope_outflow|meters|
hillslope_rz_storage|meters|
hillslope_unsat_storage|meters| 
hillslope_sat_deficit|meters| 
hillslope_return_flow|meters| 
hillslope_detention_store|meters| 
hillslope_area|sq meters| 
preday_hillslope_unsat_storage|meters| 
preday_hillslope_rz_storage|meters| 
preday_hillslope_sat_deficit|meters|  
preday_sat_deficit|meters|  
preday_hillslope_return_flow|meters|  
preday_hillslope_detention_store|meters|      

[Back to top](#hillslope-output-filter-variables)     

#### Hillslope: Ground Water    
Variable Name|Units|Description
|--------------------|---------------------------|-----------------|         
gw.storage|m (water)|  
gw.NO3|kgN/m2| 
gw.NH4|kgN/mw| 
gw.DOC|kgC/m2| 
gw.DON|kgN/m2|
gw.Qout|m/m2/day| 
gw.NO3out|kgN/m2/day| 
gw.NH4out|kgN/m2/day| 
gw.DONout|kgN/m2/day| 
gw.DOCout|kgC/m2/day| 
gw.hourly_Qout|m/m2/day| 
gw.hourly_NO3out|m/m2/day|
gw.hourly_NH4out|kgN/m2/day| 
gw.hourly_DONout|kgN/m2/day| 
gw.hourly_DOCout|kgC/m2/day| 



