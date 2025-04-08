## Hillslope **OUTPUT FILTER** variables     
(for output filter _level_ name basin)     
⚠️ (hillslope variables can only be output at the basin level, can not use the _level_ name hillslope in a filter)    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    

ℹ️ Output Filters give the user more control and more options over desired output.    
Only limited predetermined (legacy/_STANDARD_) hillslope output variables are generated when the -h command line option is used rather than the -of command line option.    
Only one command line output option can be used in a RHESSys run - either:    
**Output Filter output (-of command line option)** (RECOMMENDED)     
OR    
legacy/_Standard_ output (-b, -h, -z, -p, -c command line options)  

* Hillslope variables can only be aggregated FROM the hillslope level to Basin level - but can not be output AT the Hillslope level.    
* If hillslope associated output variables are desired for a specific hillslope - you may want to run just the specific hillslope as a single basin (i.e. make a worldfile where just the hillslope of interest is used as the basin).    
* For hillslope variable output, the filter must be run for **Basin** output and any hillslope output variables must be preceeded by hill. (i.e. hill.streamflow_NO3) in the Basin filter variable list.    
    * This will output the streamflow_NO3 for all hillslopes collectively (i.e. the entire basin), but not for each individual hillslope in the basin.    
    * To generate hillslope variable output for each individual hillslope, each hillslope would have to be run as its own separate basin (i.e. if your basin has 5 hillslopes (aka subbasins defining the _hillslope level), then make a separate worldfile for each of the 5 hillslope (aka subbasin) areas, and run each separately with a Basin level output filter. For example:    
        * Make worldfiles for hillslope1, hillslope2, etc...    
        * Run hillslope1 with a Basin level output filter listing the variable hill.streamflow_NO3        
        * Run hillslope2 with a Basin level output filter listing the variable hill.streamflow_NO3    
        * etc... for each hillslope    
        * This would then give you the nitrate for each individual hillslope (aka subbasin)    



# Daily Hillslope Output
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
