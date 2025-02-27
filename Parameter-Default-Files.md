Parameter Default files (parameter definition files) can be thought of as parameters describing typical soil, vegetation, and land use characteristics. The specific default files that will be used, and the values used for each variable within those default files, will vary depending on the project at hand. While the typical default files available reflect general parameter values, [sensitivity analysis/calibration](https://github.com/RHESSys/ParameterLibrary/wiki) is typically necessary to fine tune values as characteristics can vary significantly across different ecosystems due to differences in species composition, soil properties, and climate.    

1. [Basin Default File Parameters](#basin-default-file-parameters)  
2. [Hillslope Default File Parameters](#hillslope-default-file-parameters)    
3. [Zone Default File Parameters](#zone-default-file-parameters) 
4. [Soil Default File Parameters](#soil-default-file-parameters) (aka Patch def file params)
5. [Landuse Default File Parameters](#landuse-default-file-parameters)
6. [Canopy Strata Default File Parameters](#canopy-strata-default-file-parameters)    
7. [Fire Default File Parameters](#fire-default-file-parameters)

#### Default files
The Default files contain parameters that describe characteristics of the variables associated with each object (level) of the spatial hierarchy. Each parameter is assigned a value that stays constant through time, these control the performance of the parameters associated with an object. For example, the patch object would have default files associated with it that describe the characteristics of the soil type identified in each patch. Such parameter files are associated with each level of the spatial hierarchy. A library of commonly used parameter files assigned to specific soil, vegetation, and land use types has been developed based on extensive literature research and calibration. These can be obtained from the [RHESSys Parameter Library](https://github.com/RHESSys/ParameterLibrary).    

Each level of the spatial hierarchy contains (at minimum) a default identifier (ID) number. This ID number maintains consistency of every object from basin through strata for all IDs associated with a level (i.e. when using multiple soil types in a watershed, the patch level would have multiple soil IDs associated with it).    

Default ID numbers must be whole numbers, and are unique to a spatial level. The same number can be used in default files at different spatial levels, but when a spatial level is associated with multiple default files, each respective default file for that level must have a different number (i.e. two soil files using ID numbers 1 and 2, and three vegetation files using ID numbers 1, 2, and 3 is acceptable).

* The basin default file structure primarily contains only the default file identifier (ID). 

* The Hillslope default file can include parameters associated with the timing, drainage, and movement of groundwater flow and storage associated with the hillslope object.    
💁‍♀️ Code legacy requires that the object/level is still named hillslope, but with [current code and practice](https://github.com/RHESSys/RHESSys/wiki/Parallelization#hillslope-object) - this level actually referse to the subbasins within the full watershed basin.     

* The zone default file contains atmospheric parameters associated with zone objects. The values provided in the standard zone default file (and set in the code) are likely to be reasonably invariant for many environments, therefore, is a good first source in the absence of atmospheric research specific to a study site.

* Soil default files describe characteristics of particular soil types associated with the patch object. Soil files address the routing and input of water at the patch level, vertical soil moisture processing, soil biogeochemistry, litter processes, and fluxes such as infiltration, saturation zone recharge, and soil nutrient cycling.    

* Land use default files can characterize an area as undeveloped or developed by altering infiltration due to roads and accounting for additional nitrogen and water inputs from irrigation and septic tanks.    

* The stratum default files describe characteristics of different vegetation types and associated processes such as carbon allocation, radiation interception, respiration, stomatal physiology, phenology, etc...    

The standard naming convention is to include the extension .def to all definition files - all soil type .def files should begin with the prefix soil, all vegetation type .def files should begin with the prefix veg, i.e.:
basin.def, hill.def, zone.def, lu_undev.def, soil_sandyloam.def, veg_douglasfir.def    

At minimum, definition files must include a default_ID parameter. If no other parameters are defined in a def file, then predetermined values defined in the RHESSys code will be used for all other parameters. RHESSys code defines zone parameter values based on ‘standard’ atmospheric values, vegetation values are defined for a conifer, soil values are set to a sandy loam, and land use is set to undeveloped. You can include all available applicable parameters in a def file, or include just the ones that you want to differ from the value set as the default value in the code. Parameters included in the def files must contain the value you want to assign to a parameter, and the exact parameter name (if the parameter name is incorrect, then RHESSys will use the default value set in the code). Format for all def files is a value followed by the parameter name. Example of a definition file (zone.def):    

    1.000000           zone_default_ID    
    0.000029           atm_trans_lapse_rate    
    0.001500           dewpoint_lapse_rate    
    10.000000          max_effective_lai    
    0.006400           lapse_rate    
    0.025400           pptmin    
    0.750000           sea_level_clear_sky_trans    
    0.400000           temcf    
    1.000000           wind    
    0.000000           max_snow_temp    
    -1.000000          min_rain_temp    
    0.001600           n_deposition (kg/m2/yr)  
  
This file could include:

* Only the zone_default_ID (so the default values are used for each parameter)
* zone_default_ID + all zone parameters
* zone_default_ID + just a few parameters where you want to use a value other than the value set in RHESSys code
* This structure applies to all def files (basin, hill, zone, soil, land use, veg)

As of RHESSys version 5.16, all parameter values included in a definition file will be read in and set by the precise parameter name labeling the value (as defined within RHESSys code), rather than by an expected order. In versions of the code prior to 5.16, RHESSys expects all definition file parameter values to be listed in the definition files, and they must be in a specific order, i.e. in soil def files, the value listed on the first line would correspond to the parameter _patch_default_ID_, the value listed on the second line would correspond to the parameter _theta_psi_curve_, etc…, regardless of the accuracy of the parameter name that labels that value. 

In RHESSys code after version 5.16 - the _label_ attached to a value, rather than the _order_ in which it occurs, is used to define the definition file parameter value. Therefore, inaccurate/misspelled parameter names in a definition file will be ignored by RHESSys code, and the default value set in the code will automatically be used for the mislabeled parameter.  

For example, the default vegetation parameter values within the code are set to an evergreen (conifer) vegetation type. The default value set in the code for the _direct radiation absorption coefficient_ (K_absorptance) parameter found within the vegetation definition file is 0.80. However, if you are running your model with a vegetation type of grass - you want the model to run with a K_absorptance value of 0.65. If the parameter name in your grass definition file for the _direct radiation absorption coefficient_ is not included or misspelled (i.e. K_apsorbtance rather than the correct spelling of K_absorptance - as has often found to be the case!), then the conifer tree default value for K_absorptance of 0.80 will be used rather than the 0.65 you want for grass.    

The default values defined in the code for each definition file parameter are listed below (note: within the RHESSys code - _vegetation_ default values are set to those for a _conifer_, _soil_ default values are set to those for the soil type _sandyloam_, _land use_ default values are set to _non-developed_, and _hillslope/zone_ default values are set to _general/standard_ values.) 


Other than the required default_ID for each definition file type, all parameters are optional - if a parameter is not included then the default value set in the code is used.    

[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)
## Basin Default File Parameters    

  Variable Name | Description|	Units| Default Value  | Notes  
|-------|---------|-----------|----|------------------------|    
basin_default_ID|Unique identifier |whole number  |1  |must use a unique # for each basin default file being referenced in project (usually only 1 basin default file is used); # corresponds to basin_parm_ID state variable used in worldfile       
wyday_start|Day of year marking start of the water year|Day of year|274<br>(Oct 1)|only used when employing dynamic phenology in a vegetation default file; should not be used unless certain expertise is involved          

[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)
## Hillslope Default File Parameters    
  
Variable Name|	Description|	Units| Default Value|Notes    
|-------|----------------------------|-----------|----------|-----------------|
hillslope_default_ID|Unique Identifier |Whole number| 1 |must use a unique # for each hillslope default file being referenced in project; # corresponds to hill_parm_ID state variable used in worldfile - not to be confused with the spatial hillslope_ID     
gw_loss_coeff| Percent of groundwater store lost to stream |  | 1 |
n_routing_timesteps|Number of routing timesteps  |  | 24
gw_loss_fast_threshold|Fast groundwater loss threshold  |  | -1|Any amount of groundwater storage over the threshold is routed at the faster loss coefficient 
gw_loss_fast_coeff|Fast groundwater loss coefficient  |  | 3.0*gw_loss_coeff|Controls the proportion of "fast" groundwater that contributes to baseflow, defaulted to 3x gw_loss_coeff; Other params sensitive to this param: gw_loss_coeff, sat_to_gw_coef (in soil def file);<br>This param matters when gw_loss_fast_threshold is > 0 

[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)

## Zone Default File Parameters   

Variable Name|	Description|	Units| Default Value|Notes    
|-------|----------------------------|------|-----|--------------------------|    
zone_default_ID| Unique Identifier | Whole number | 1 |must use a unique # for each zone default file being referenced in project; # corresponds to zone_parm_ID state variable used in worldfile - not to be confused with the spatial zone_ID       
atm_trans_lapse_rate|	Lapse rate of atmospheric transmissivity with elevation|	1/metre   | 0.000029
dewpoint_lapse_rate|	Lapse rate of dewpoint with elevation|	º C /metre | 0.0015
max_effective_lai |Maximum effective lai to be used with lai temperature adjustment|	metres/metres | 10
lapse_rate|	Temperature lapse rate with elevation|	º C /metre | 0.0064
pptmin|	Minimum precipitation to intiate cloud cover|	metres | 0.0254
sea_level_clear_sky_trans|	Sea level clear sky transmissivity|	range 0-1 | 0.75
temcf|	Daylight average temperature coefficient|	dimensionless<br> (0.212 if sine from assumed) | 0.4
trans_coeff1|  Coefficient on atmospheric transmissivity calculation|  |  -999
trans_coeff2|  Coefficient on atmospheric transmissivity calculation |  | 2.2
trans_coeff1_sum| Coefficient on atmospheric transmissivity calculation in summer |  |  -999
trans_coeff2_sum|Summer transmissivity coefficient 2  |  |  -999|Atmospheric transmissivity coefficient
trans_startmonth_sum|Transmissivity summer start month  |  |  5|Summer start month for zone atmospheric transmissivity
trans_coeff1_win|Winter transmissivity coefficient 1  |  |  -999|Atmospheric transmissivity coefficient
trans_coeff2_win|Winter transmissivity coefficient 2  |  |  -999|Atmospheric transmissivity coefficient
trans_startmonth_win|  What month do you switch to using winter transmissivity coefficients|  |  11
wind| Wind speed | metres/s | 1
max_snow_temp|	Maximum temperature at which precip falls as snow|	º C | 1
min_rain_temp|	Minimum temperature at which precip falls as rain|	º C | -1
n_deposition|  Nitrogen Deposition |  | 0.001/365.0
wind_direction|Wind Direction| |180|Used to estimate fire spread in WMFire
lapse_rate_tmax| Maximum temperature lapse rate with elevation (defaults to lapse rate)|	º C/meter | lapse_rate
lapse_rate_tmin| Minimum temperature lapse rate with elevation (defaults to lapse rate)|	º C/meter | lapse_rate
lapse_rate_tavg |Average temperature lapse rate | | lapse_rate |Distributes average temperature measured at base station across elevation of watershed   
wet_lapse_rate| Temperature lapse rate with elevation when its raining  |  |  0.0049
lapse_rate_precip_default| Change in precipitation with elevation |  |  -999
psen.pthresh|Precipitation scaling stochasticity threshold  |  |  0|Precipitation threshold amount to use low or high sensitivity parameters
psen.ptypelow|Precipitation scaling stochasticity type flag for low rain amounts  |  |  1|If > 0, uses a normal distribution to generate random scaling factor - otherwise, uses uniform distribution; use psen params if looking at a particular storm - single year with a couple of storm events - otherwise too computationally intense
psen.p1low|Precipitation scaling stochasticity parameter 1 for low rain amounts  |  |  0|If psen.ptypelow>0, this is the mean of a normal distribution. Otherwise, it is the minimum of a uniform distribution
psen.p2low|Precipitation scaling stochasticity parameter 2 for low rain amounts  |  |  0|If psen.ptypelow>0, this is the standard deviation of a normal distribution. Otherwise, it is the maximum of a uniform distribution
psen.ptypehigh|Precipitation scaling stochasticity type flag for high rain amounts  |  |  1|If > 0, uses a normal distribution to generate random scaling factor. Otherwise, uses uniform distribution.
psen.p1high|Precipitation scaling stochasticity parameter 1 for high rain amounts  |  |  0|If psen.ptypelow>0, this is the mean of a normal distribution. Otherwise, it is the minimum of a uniform distribution
psen.p2high|Precipitation scaling stochasticity parameter 2 for high rain amounts  |  |  0|If psen.ptypelow>0, this is the standard deviation of a normal distribution. Otherwise, it is the maximum of a uniform distribution
ravg_days|Running average days  |  |  6|Number of days over which to compute a running average of daily temperature
search_x|Search x grid direction | |3376<br>the default value is for DayMet data which has grid around 4km by 4km|Resolution of climate grid in x direction used to search for base stations
search_y|Search y grid direction | |4638|Resolution of climate grid in y direction used to search for base stations
res_patch|Patch resolution | |100|Patch resolution for climate grid interpolation, used to calculate inverse distance weighting method
grid_interpolation|Climate grid interpolation flag | |0<br>change the default to not do interpolation NREN 2019/1019|Interpolate gridded netcdf data from multiple base stations to individual patches
atm_C02| Atmospheric CO2 concentration | ppm | 322|Default based on preindustrial value -  change atm_CO2 value to reflect CO2 level during period of simulation interest    
     
[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)

## Soil Default File Parameters    
[[Parameterizing areas of rock or water]]  

Variable Name|Description|Units|Default<br>Value|Notes                                                    |   
|---|---|---|---|-----------------------------------------------------------------------------------------|


| variable name    	| Description                                      | Units        	| Default Value 	| Notes                                                                                                                                                                                                                                                                                                                                                                                                                                    	|
|------------------	|---------------------------------------|-------|------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
patch_default_ID | Unique Identifier in the soil default file used by patch objects to indicate associated soil files |	Whole number | 3| ▪️  Soil def file associated with patch level object ▪️  Generally called soil def file as  contains parameters for soil characteristics ▪️  ID parameter in def file named patch_default_ID ▪️   must use unique # for each soil def file being referenced in project ▪️   # corresponds to soil_parm_ID state variable used in worldfile within patch level object ▪️   not to be confused with the patch level object state variable patch_ID in the worldfile    
theta_psi_curve| Choice of <br>theta-psi curve|	1 or 2| 1
Ksat_0|	Saturated hydraulic<br>conductivity at surface|	metres/day | 3
Ksat_0_v | | | 3
cap_rise_max | | | 0.8
m| Decay of saturated<br>hydraulic conductivity <br>with saturation deficit|	1/ (metre of water) | 0.12
m_v | | | 0.12
porosity_0|	Porosity at soil surface|	range (0 - 1) | 0.435
porosity_decay|	Porosity scaling<br> parameter with depth -<br> porosity decays as|	1/metre | 4000
P3| Van.G. parameter - <br>should be renamed -<br>only used if<br> theta_psi_curve is 2;|	dimension<br>less | 0
pore_size_index|	Soil pore<br> size index|	dimensionless | 0.204
psi_air_entry|	Soil air <br>entry pressure|	metres of water | 0.218
psi_max|	Maximum soil water tension,<br> psi, >psi_air_entry|	metres of<br> water | 0.001
soil_depth|	Maximum soil depth|	metres | 200|**This is actually depth to bedrock**
m_z|	Decay of saturated<br> conductivity with<br> actual soil depth. |	1/metres | m/<br>porosity_0|If porosity does not scale with depth then m_z should be m/porosity_0    
mz_v | | | m_v/<br>porosity_0
soil_water_cap | | |formula
detention_store_size|	Surface detention<br> storage capacity|	metres of<br> water | 0
deltaZ|	Soil depth over <br>which soil heat <br>flux is computed - <br>use 0 to ignore <br>heat flux model|	metres | 1
active_zone_z|	Active zone for <br>potential exfiltration<br> calculations|	metres | 5|a large number will cause saturation deficit to be used    
maximum_snow_<br>energy_deficit|	Maximum degree day<br>energy deficit<br>accumulation for snowpack|	º C days | -10 |Delayed Onset of Snowmelt: Increasing maximum energy deficit (from -10 to -20) allows snowpack to accumulate more cold content (negative energy) before it starts melting; allows snowpack to "hold" onto more cold energy, delaying point it begins to melt, especially after winter when temps begin to rise.    
snow_water_capacity|	Snowpack water<br> holding capacity|	metres of<br> water | 0
snow_light_ext_coef|	Radiation extinction<br> coefficient through<br> the snowpack |	dimension<br>less | 10000|a high value will assume complete radiation absorption by snowpack    
snow_melt_Tcoef|	Temperature melt <br>coefficient|	metres of<br> water / º C | 0.05
max_heat_capacity|	Maximum soil <br>heat capacity |	J/m3/º K | 0|0 will ignore heat flux model    
min_heat_capacity|	Minimum soil <br>heat capacity |	J/m3/º K | 0|0 will ignore heat flux model
albedo|	Soil albedo|	range (0 - 1) |0.28
N03_adsorption_rate|	Maximum nitrate absorbed <br>per kilogram of soil<br> |	range<br>(0 - 1) | 0 |The proportion of available N that can be leached i.e. % nitrate N that is temporary and should be replaced    
N_decay|	The decay rate of <br>nitrogen throughout<br> the profile|	kg N/m | 0.12
fixed_t_mult | | | -999
fixed_w_mult | | | -999
nitrif_parm_smax |parameters to reduce<br> sensitivity to water<br> stress from NGAS model| | 0.68| (Parton et al, 1996 Global Biogeochemical cycles, 10:3, 401-412)
sand|	Fraction of the <br>soil that is sand |	range<br> (0 - 1) | 0.7|sand + clay + silt must equal 1    
clay|	Fraction of the <br>soil that is clay |	range<br>(0 - 1) | 0.1 |sand + clay + silt must equal 1    
silt|	Fraction of the <br>soil that is silt |	range<br>(0 - 1) | 0.2 |sand + clay + silt must equal 1    
sat_to_gw_coeff| the amount of water<br> moving from the <br>saturated store to<br> the groundwater store;<br> bypasses roots|% | 0.0
snow_albedo_flag| | | age
bats_b | | | 2
bats_r3 | | | 0.3
fs_spill | | | 1
fs_percolation | | | 1
fs_threshold | | | 0.2
theta_mean_std_p1 | relationship between<br> mean soil moisture<br> and its variance () | | 0
theta_mean_std_p2 | relationship between<br> mean soil moisture<br> and its variance () | | 0
gl_c |cuticular conductance|m/s | 0.0062
gsurf_slope | slope of soil moisture vs soil moisture conductance (to evaporation) curve | | 0.01
gsurf_intercept | intercept of soil <br>moisture vs soil <br>moisture conductance <br>(to evaporation) curve | | 0.001
p4 | | | -1.5
DOM_decay_rate | decay of dissolved <br>organic matter with <br>soil depth (distribution<br> of total with depth) | | 0.05 
NH4_adsorption_rate | | | 0.000005
DON_production_rate | DON production as <br>a function of <br>mineralization rate | | 0.03
DOC_adsorption_rate | | | 0.000023
DON_adsorption_rate | | | 0.000001
interval_size | | | INTERVAL_SIZE
recompute_gamma_flag | | | 1
overstory_height_thresh | | | 6
understory_height_thresh | | | 4

[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)    

## Landuse Default File Parameters  

Variable Name| Description|Units|Default Value| Notes   
----------------|----------|------|---|----------------------------| 
landuse_default_ID| Unique Identifier|	Whole number | 1 |must use a unique # for each land use default file being referenced in project; # corresponds to the landuse_parm_ID used in the worldfile within the patch level object        
irrigation|	Irrigation application rate|	m/m2/year|0/365
fertilizer_NO3|	Fertilizer input rate as NO3|	kg/m2/year|0/365
fertilizer_NH4|	Fertilizer input rate as NH4|	kg/m2/year|0/365
septic_NO3_load|	Septic tank NO3 load|	kg/m2/year|0/365
septic_water_load|	Septic tank water load|	m/m2/year|0/365
detention_store_size|	Detention pond storage size| |0
PH|acidity or alkalinity of the soil           | |7
landuse.percent_impervious|Percent area impervious|% between 0-1<br>0=completely pervious, 1=completely impervious|0 |this affects how much water can infiltrate at the surface. If modeling a patch that is a road or sidewalk, set to 1
grazing_Closs      |Carbon lost from grazing animals| |0/365 |constant or dated sequence - it computes potential C lost due to grazing per day 
sh_g | MSR patch sharing coefficient for gaining water | range 0-1;<br>0=off<br>> 0=rate of transfer|0|applies to patches within a patch family<br>[usage info](https://github.com/RHESSys/RHESSys/wiki/Information#landuse-definition-file-parameters-sh_g--sh_l)
sh_l | MSR patch sharing coefficient for losing water | range 0-1;<br>0=off<br>> 0=rate of transfer|0|applies to patches within a patch family<br>[usage info](https://github.com/RHESSys/RHESSys/wiki/Information#landuse-definition-file-parameters-sh_g--sh_l)
msr_sat_transfer_flag |Flag to toggle patch family routing of saturated water  |0 (off) or 1 (on)|0|Probably shouldn't be used as there really isn't a meaningful reason to route extra sat water for multiscale routing
shading_flag |Flag to invoke shading of patches within the patch family   |0 (off) or 1 (on)|1|Effect is unlikely to be huge, and can typically be safely left on<br>([more info](https://github.com/RHESSys/RHESSys/wiki/Information#landuse-definition-file-parameter-shading_flag))    
routing_threshold| The threshold a patch within a family must exceed to move water between patches of that family| mm per m depth|  0.001  |When the patches within a patch family compare their individual moisture contents against the mean, this is the threshold a patch in a patch family must exceed to move water between patches of that family. If the difference from the mean (e.g. the deficit or excess) doesn't exceed this threshold, it's ignored. In most cases should be left at the default value.


[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)

## Canopy Strata Default File Parameters    
[[Parameterizing areas of rock or water]]    

|Variable Name|Description|Units|Default<br>Value|Notes| 
-----|----------------------------------------------|-|-:|---------------------|
|stratum_default_ID | Unique Identifier in the vegetation default file used by stratum objects to indicate associated veg (stratum) default files|Whole number |7|  the veg default file is associated with the canopy strata level object, it is generally called a veg default file as it contains parameters for vegetation characteristics - but the ID parameter in the default file is named stratum_default_ID - this ID is not to be confused with the canopy strata level object ID; must use a unique # for each veg default file being referenced in project; # corresponds to the  veg_parm_ID state variable used in the worldfile within the canopy strata level object - not to be confused with the canopy_strata_ID |    
epc.veg.type|Vegetation type|	TREE or GRASS | TREE
K_absorptance|	incomingDirect radiation absorption coefficient|range 0-1| 0.8
K_reflectance|	incoming Direct radiation reflection coefficient i.e albedo|range 0-1| 0.1
K_transmittance|Direct radiation transmittance coefficient|range 0-1| 0.1
PAR_absorptance|incoming PAR radiation absorption coefficient|range 0-1| 1.0
PAR_reflectance|incoming PAR radiation reflection coefficient i.e albedo|range 0-1| 0.0
PAR_transmittance|PAR radiation transmittance coefficient|range 0-1| 0.0
epc.ext_coef|	Canopy light extinction coefficient|range 0-1| 0.5|Beer’s Law extinction coefficient
specific_rain_capacity|	Intercepted rain storage capacity per LAI|metres/LAI | 0.00024
specific_snow_capacity|	Intercepted snow storage capacity per LAI|metres/LAI | 0.00024
wind_attenuation_coef|	Wind speed attenuation through canopy |1/metres| 0.4|exponential decay    
ustar_overu<br>(u*/u)|Average friction velocity 	|||(a function of the Reynold's shear stress or average covariance between upward and horizontal instantaneous wind speeds);<br> IF u*/u ratio is available for aerodynamic conductance computation then use it; otherwise set to -999.9|(metres/s) /<br>(metres/s)| -999.9    
mrc.q10|Q10 for maintenance respiration (The proportional change in respiration per 10°C rise in temperature)|dimension-<br>less| 1.5    
mrc.per_N|	Maintenance respiration per unit nitrogen|Kg C/<br>kg N/day | 0.21
epc.gr_perc|	Percent of new carbon allocation that is lost to growth respiration|range 0-1| 0.2
lai_stomatal_fraction|	Stomatal fraction|range 0-1| 1.0|the fraction of the total Leaf Area Index (LAI) that is effective for stomatal conductance
epc.netpabs_age_mult |Net fPAR age multiplier |0-1 | 0.0|(percent) multiplier (added to 100%) on the sunlit and shaded netpabs (before used in compute_farq_psn), modifying only the leaf age < 1 year component (leafc_age1)
epc.netpabs |Net fPAR effectively absorbed | | 0.7|if netpabs_sunlit or netpabs_shaded are not provided, they are intialized using netpabs
epc.netpabs_sunlit |photon efficiency sunlit leaves|mol/mol | 9999|Net fPAR effectively absorbed for sunlit; Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from shaded)    
epc.netpabs_shade|photon efficiency shaded leaves|mol/mol |9999|Net fPAR effectively absorbed for shaded; Modified by leaf age and netpabs_age_mult, then used in compute_farq_psn (separate from sunlit)
epc.flnr_age_mult |ratio of first year/older leaf flnr|ratio | 0.0|fraction of nitrogen in rubisco (higher values give you more efficient (carbon wide) leaves, higher for younger leaves
epc.flnr|	Ratio Leaf nitrogen in Rubisco to leaf nitrogen|Kg/kg| 0.1|fraction of nitrogen in rubisco in needles; a higher flnr value means leaf is more efficient at processing CO2, efficient at using photosynthate
epc.flnr_sunlit |fraction of leaf N in rubisco for sunlit leaves|0-1 | 9999|
epc.flnr_shade |fraction leaf N in rubisco forshaded leaves|0-1 | 9999|
epc.ppfd_coef|	Shape parameter for APAR / conductance hyperbola curve|s/metres2/<br>micromol| 0.03
epc.topt|	Optimum air temperature for stomatal conductance|º C | 15
epc.tmax|	Maximum air temperature for stomatal conductance|º C | 40
epc.tcoef|	Coefficient of temperature curve for stomatal conductance|dimension-<br>less |0.2
epc.psi_open|	Leaf water potential for full stomatal conductance|Mpa | -0.65
epc.psi_close|	Leaf water potential for complete stomatal closure|Mpa | -2.5
epc.vpd_open|	Vapour pressure deficit for full stomatal conductance|Pa | 0.0
epc.vpd_close|	Vapour pressure deficit for complete stomatal closure|Pa | 3500
epc.gl_smax|	Maximum stomatal conductance|metres/s | 0.006 | Jarvis
epc.gl_smax_sunlit | | | 9999
epc.gl_smax_shade | | | 9999
epc.gl_c|	Leaf-scale cuticular conductance|metres/s | 0.00006
gsurf_slope|	Slope of nonvascular conductance vs storage curve - use 0 for vascular strata|dimension-<br>less | 0.0
gsurf_intercept|	Intercept for nonvascular conductance vs storage curve|dimension-<br>less | 1<sup>6</sup>
epc.phenology_flag|	Phenology flag | [STATIC](https://github.com/RHESSys/RHESSys/wiki/Phenology#static-phenology),<br> [DYNAMIC](https://github.com/RHESSys/RHESSys/wiki/Phenology#dynamic-phenology),<br> [DROUGHT](https://github.com/RHESSys/RHESSys/wiki/The-Mediterranean-Grassland-Phenology-Model) | STATIC | grasses should be set to DYNAMIC; shrubs should be set to STATIC
epc.phenology.type|	Phenology type|	EVERGREEN or<br> DECIDUOUS | EVER-<br>GREEN
epc.max_lai ([Use code default value](https://github.com/RHESSys/RHESSys/wiki/Information#canopy-strata-definition-file-parameter-epcmax_lai))|	Maximum leaf area|	meters2/kg C | 30|[Additional Info](https://github.com/RHESSys/RHESSys/wiki/Information#canopy-strata-definition-file-parameter-epcmax_lai)       
epc.proj_sla|	Specific leaf area|	meters2/kg C | 9
epc.lai_ratio|	All-sided LAI / one-sided LAI ratio|	dimension-<br>less | 2.6
epc.proj_swa|	Specific wood area |m/m <br>1/kg C | 1.4|(i.e Plant Area Index (PAI) per kg C of stem biomass)    
epc.leaf_turnover|	Annual leaf turnover fraction|range 0-1 | 0.27 | percent of leaves that die annually
epc.day_leafon|	Start of growing season|range 1-365 | 91
epc.day_leafoff|	Beginning of leaf drop|	range 1-365| 260
epc.ndays_expand|	Number of days for leaf out period|	# days | 30
epc.ndays_litfall|	Number of days for litterfall period|	# days | 30
epc.leaf_cn|	Carbon:nitrogen ratio of leaves|Kg C/Kg N | 45
epc.leaflitr_cn|	Carbon:nitrogen ratio of leaf litter after translocation|Kg C/Kg N | 70 
min_heat_capacity|	Maximum stratum heat capacity - 0 will ignore heat flux model|	J/m3/ºK | 0
max_heat_capacity|	Minimum stratum heat capacity - 0 will ignore heat flux model|	J/m3/ºK | 0
epc.allocation_flag|	Carbon Allocation strategy|Constant,<br> Dickenson,<br> Waring,<br> Combined | Waring |(grasses should be set to combined)
frootc_density_scale|Fine root<br>density|  |-9999|Fine root density scale refers to a measurement or rating system used to assess the density or abundance of fine roots in a specific area of soil. The scale can range from low to high density, indicating the amount of fine roots present in the soil. A low density scale implies sparse distribution of fine roots, whereas a high density scale suggests a dense network of fine roots in the soil.
epc.<br>storage_transfer_prop|max proportion net assimilation allocated to growth|range 0-1| 0.7|Amount of this year's annual allocation to be used <br>value < 1.0 will maintain a carbon store for use in bad years    
epc.cpool_mort_fract | NSC pool mortality fraction| | 0.001|Fraction of total plant C in NSC pool below which drought stress mortality occurs- can be interpreted as the fraction of the stand biomass that died
epc.froot_turnover|	Annual fine root turnover fraction |range 0-1 | 0.27|(percent carbon per year)    
epc.deadleaf_turnover | Dead leaf turnover| | 1.0|Only used for grasses; Proportion of standing (but dead) grass to move into litter pool; important with grass understory; default value of 1.0 turns off use of deadleaf - value other than 1.0 should be used for grasses
epc.livewood_turnover |annual sapwood turnover |0-1 | 0.7
epc.kfrag_base | | | 0.01
epc.max_daily_mortality |background mortality rate (max) |0-1 | 0.005
epc.min_daily_mortality |background mortality rate (min)|0-1 | 0.005
epc.<br>daily_mortality_<br>threshold | | | 0|tree age above which mortality rates begin to linearly decline from epc.max_daily_mortality to long term epc.daily_mortality_threshold - if the daily mortality threshold = the max daily mortality - this threshold doesn't matter; this is used to "pretend" self thinning  
epc.froot_cn |fine root carbon to nitroge ratio |kgC/kgN | 139.7
epc.livewood_cn |sapwood carbon to nitrogen ratio|kgC/kgN | 200
epc.leaflitr_flab | | | 0.31
epc.leaflitr_fcel | | |
epc.leaflitr_flig | | | 0.24
epc.frootlitr_flab | | | 0.23
epc.frootlitr_fcel | | |
epc.frootlitr_flig | | | 0.36
epc.deadwood_fcel |fraction of deadwood carbon that is allocated to fast-cycling ecosystem carbon pools | | | influences decomposition rate of deadwood and how quickly its carbon is recycled back into ecosystem, impacting nutrient cycling & carbon dynamics. Adjusting this parameter can affect the overall carbon balance and the availability of nutrients for plant growth
epc.deadwood_flig | | | 0.48 
epc.alloc_frootc_crootc |New fine root to coarse root C allocation| | 1
epc.alloc_frootc_leafc |New fine root to new leaf C allocation| | 1.325
epc.alloc_crootc_stemc |New coarse root to new stem C allocation | | 0.3
epc.alloc_stemc_leafc | | | 1.62
epc.<br>alloc_livewoodc_woodc | | | 0.073
epc.maxlgf |Maximum leaf growth factor | | 0.05|controls the upper limit on the potential growth rate of leaves, impacting the rate at which leaf area can expand, can influence overall plant productivity and evapotranspiration rates by affecting the leaf area available for transpiration
epc.<br>alloc_prop_day_growth |proportion of daily growth (carbon allocation) allocated to different plant components | | 0.5|controls the proportion of NPP that is allocated to growth rather than NSC storage    
epc.<br>dyn_alloc_prop_<br>day_growth | | | 0
epc.<br>daily_fire_turnover | | | 0.0
epc.<br>height_to_stem_exp |Height to stem carbon relation exponent|m Kg C | 0.57 | set value
epc.<br>height_to_stem_coef |Height to stem carbon relation coefficient |m Kg C | 4.55|Scaled by stem density; [Setting a value](https://github.com/RHESSys/RHESSys/wiki/Information#epcheight_to_stem_coef)    
epc.min_leaf_carbon | | | 0.0005
epc.max_years_resprout | | | 100
epc.<br>resprout_leaf_carbon | | | 0.001
epc.litter_gsurf_slope | | | 0.0
epc.<br>litter_gsurf_<br>intercept | | | 1<sup>8</sup>
epc.coef_CO2 | | | 1.0
epc.<br>root_growth_<br>direction |root C to depth curve |per kg root C | 0.7|Allometric shape parameter determining rate of change in rooting depth per unit C;<br>increasing value will increase depth    
epc.root_distrib_parm |root C to depth curve |per kg root C | 19|Allometric coefficient determining vertical distribution of rooting depth; depth and lateral extent of plant roots;<br>decreasing value will increase depth  
epc.max_root_depth | | | 9999|recommend not setting & let model determine    
epc.crown_ratio |Ratio of crown length to total height of tree | | 0.6|(length of tree from base of live crown to top); proportion of the tree's height that contributes to photosynthesis and transpiration; affects overall productivity & energy balance. Influences light interception, growth, & evapotranspiration processes.    
epc.max_stem_density | | | 1.5 
epc.<br>resprout_stem_<br>density | | | 0.03
understory_mort | | | 1
consumption | | | 1
overstory_mort_k1 | | | -10
overstory_mort_k2 | | | 1
epc.gs_tmin |growing season minimum temperature  |degrees C | -2|important when epc.phenology_flag = DYNAMIC
epc.gs_tmax |growing season maximum temperature |degrees C | 5|important when epc.phenology_flag = DYNAMIC
epc.gs_vpd_min |growing season minimum vapor pressure deficit |Pa | 900|important when epc.phenology_flag = DYNAMIC
epc.gs_vpd_max |growing season maximum vapor pressure deficit |Pa | 4100|important when epc.phenology_flag = DYNAMIC
epc.gs_dayl_min |growing season day length minimum |seconds | 36000|This with gs_dayl_max, gs_psi_min/max together determine the Growing Season Index (GSI), or when green-up and senescence occur. These thresholds constrain the GSI - if any of these variables are above or below the min or max, it could set the GSI to be below the threshold for growth, or zero, causing senescence; important when epc.phenology_flag = DYNAMIC
epc.gs_dayl_max | |seconds | 39600|see epc.gs_dayl_min
epc.gs_psi_min | | | -15|see epc.gs_dayl_min
epc.gs_psi_max | | | -14|see epc.gs_dayl_min
epc.gs_ravg_days |# of days over which stomatal conductance (gs) is averaged | | 6| helps smooth out daily fluctuations in stomatal conductance, providing a more stable value that reflects the plant's response to environmental conditions over a specified period. Averaging period can influence transpiration & overall water use; can affect how sensitive the model is to short-term variations in environmental factors.
epc.gsi_thresh |threshold value for the growing season index (GSI) | | 0.5| sets the value above which the conditions are deemed suitable for plant growth, triggering processes like leaf-out and active photosynthesis. Adjusting this threshold can impact the model's representation of phenological events and growing season length
epc.gs_npp_on |switch to turn on drought-deciduous senescence functionality| | 1|must also set the epc.phenology_flag to DROUGHT
epc.gs_npp_slp | | | 187|important for senescence 
epc.gs_npp_intercpt | | | 197|important for senescence 
epc.<br>max_storage_percent |Maximum NSC storage percent| | 0.2|Max % of plant total structural C that NSC pool is allowed - once reached additional carbon not allocated to NSC pool; should be greater than 0.1 (some where between 0.2 and 0.3 is probably right)
epc.<br>min_percent_leafg |Minimum % of total biomass stored for leaf growth | | =|epc.leaf_turnover<br>(this should be less than 0.01 but prob closer to 0.001; controls when depletion of NSC storage to maintain leaf growth is triggered (as threshold percent of leaves of total biomass - if leaf biomass percent falls below this threshold the NSC pool is accessed))    
epc.dickenson_pa |leaf to root allocation parameter |per LAI | 0.25
epc.waring_pa | | | 0.8
epc.waring_pb | | | 2.5
epc.branch_turnover |annual branch turnover|0-1 | 0.0|proportion of branches that turn over every year
epc.Tacclim | | | 0
epc.Tacclim_intercpt | | | 3.22
epc.Tacclim_slp | | | 0.046
epc.Tacclim_days | | | 30
epc.litter_moist_coef |litter interception capacity|m water/litter carbon (kg) | 2/1000
epc.litter_density | | | 100/2
epc.nfix | | | 0
epc.edible | | | 1
epc.psi_curve |soil water retention curve | | 0| describes the relationship between soil water potential (ψ) and stomatal conductance; curve characterizes how soil retains and releases water at different soil moisture potentials, and determine how changes in soil moisture influence plant water uptake and transpiration rates
epc.psi_threshold | | | -1
epc.psi_slp | | | 0.2
epc.psi_intercpt | | | 1.0
epc.shade_sla_mult |Shaded specific leaf area multiplier |ratio | 1.0|Specific leaf area in shaded leaves (tends to be higher than sunlit leave s you can use that to multipy it (default to 1 ) so no difference; currently turned off because of instability
epc.gxylem_min_gs | | | =|epc.gl_c*10
epc.gxylem_max | | | =|epc.gl_smax
epc.LWP_gxylem_min | | | -9999
epc.<br>gxylem_recovery_rate | | | =|epc.gxylem_max*0.1
epc.gxylem_csat | | | 4.08
epc.gxylem_bsat | | | -3.47
epc.<br>alternative_ra_surface | | | 0 |
epc.<br>zero_turnover_sprouts | suppress turnover of sprouting vegetation for the initial period of growth |0 = off<br> 1 = on|1|number of years turnover suppressed based on value used for epc.leaf_turnover (i.e. if leaf turnover set to 0.25, then turnover of resprouting vegetation will be suppressed for the first 4 years, i.e. 1/.25); Plants with age less than 1/leaf_turnover will not have any turn over; account for change in rz_storage as roots grow


[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)    

## Fire Default File Parameters    
(Use default value for all parameters NOT in bold italics)      
Use the [EstimateWindDistrExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE) (included with code download under RHESSys/FIRE directory) in Rstudio to estimate the values for the following parameters (uses wind speed and wind direction observational data to generate estimates):    
wind_shift, p_rvm, mean1_rvm, kappa1_rvm, mean2_rvm, kappa2_rvm, mean_log_wind, sd_log_wind    


Variable Name| Description|Units|Default Value|Notes    
-------------|------------|-----|-------------|-----|        
fire_parm_ID|Unique identifier|Whole number|1| must use a unique # for each fire default file being referenced in project; # corresponds to the fire_parm_ID state variable used in worldfile found within the patch level object   
ndays_average|how many days to include in the averaging of patch moisture and load status||30|Probably not worth tweaking     
load_k1|k1 for the fuel load sigmoid function||3.9|related to how fuel load and fuel moisture are related to fire spread
moisture_k1|k1 for the fuel moisture sigmoid function||3.8|related to how fuel load and fuel moisture are related to fire spread
load_k2|k2 for the fuel load sigmoid function||0.07|related to how fuel load and fuel moisture are related to fire spread    
moisture_k2|k2 for the fuel moisture sigmoid function||0.27|related to how fuel load and fuel moisture are related to fire spread    
winddir_k1|the modifying constant for wind direction, depending on windspeed||0.87    
winddir_k2|intercept for wind direction, giving the probability of backing fire||0.48    
windmax|maximum wind speed to calculate relative windspeed||1    
slope_k1|k1 for the concave up slope function (k1*exp(k2*slope^2)), where sign(k2) is sign(slope)||0.91    
slope_k2|k2 for the concave up slope function (k1*exp(k2*slope^2)), where sign(k2) is sign(slope)||1.0    
ignition_tmin|the minimum temperature for a possible ignition|°C|10 
ignition_col|allows for ignition x and y coordinates; -1 if random, or give the index for the ignition column if fixed ignition||-1|    
ignition_row|allows for ignition x and y coordinates; -1 if random, or give the index for the ignition row if fixed ignition||-1|    
_**fire_write**_|Output generated: 0=no detailed fire output; 1=fire size in pixels [(please see more info)](https://github.com/RHESSys/RHESSys/wiki/Information#fire-definition-file-parameter-fire_write); 2=three grids burn/grid iteration; 3=all grids that RHESSys fed into WMFire, generates most detailed fire output--this is additional WMFire output, not RHESSys||0|Internal WMFire output for debugging; should be 0 unless testing - or calculating FRI/Probability         
fire_verbose|for debugging, printf statements giving location in code and status of fire spread||0    
_**n_rows**_|number of rows in the raster grids||-1|ascii raster files are necessary for the Patch/DEM/Hillslope/Zone maps
_**n_cols**_|number of columns in the raster grids||-1|ascii raster files are necessary for the Patch/DEM/Hillslope/Zone maps    
fire_in_buffer|Fire spread restricted/unrestricted to boundary|1=unrestricted<br>0=restricted<br> 0 or 1 only|0|If set to 1 can go out of boundary; if set to 0 stays restricted to boundary   
spread_calc_type|Alternative calculations of p_spread and p_ign||9|Temporary for model development. This is for testing, leave default     
_**mean_log_wind**_|mean of the log of windspeeds|m/s|0.494|This value relates to empirical wind distributions. Windspeed is modeled as a lognormal. [Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    
_**sd_log_wind**_|standard deviation of the log of windspeeds||0.654|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    
_**mean1_rvm**_|rvm is for a random mixed von mises distribution, bimodal for wind direction. These values are empirically estimated for the wind distribution in the climate record||1.71|This and the next four rows involve estimating empirical bimodal circular distributions for wind direction. [Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)   
_**mean2_rvm**_|||-1.91|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    
_**kappa1_rvm**_|||2.37|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    
_**kappa2_rvm**_|||2.38|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    
_**p_rvm**_|proportion of wind direction entries observed within each mode||0.411|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)   
ign_def_mod|modifier for ignition moisture_k2, multiply the threshold deficit by this value||1    
veg_k1|for ignition use veg fuel, this is a temporary parameter used in development, not likely to be retained in final model||0.8|not necessary for spread_calc_type=7 or =9
veg_k2|for ignition use veg fuel, this is a temporary parameter used in development, not likely to be retained in final model||10|not necessary for spread_calc_type=7 or =9    
_**mean_ign**_|mean number of ignitions tested per month, for a monthly poisson draw; should be scaled to use size; will affect fire return intervals (FRI)||1|Defaults to 1 if not user specified based on FRI. [Additional info for calculating FRI](https://github.com/RHESSys/RHESSys/wiki/Information#fire-definition-file-parameter-mean_ign)    
_**ran_seed**_|0 for true random seed, > 0 integer for fixed random seed--meaning deterministic and repeatable outputs; other than 0 means fixed - get the same sequence of fires occurring in same patches; use 0 for all||0    
moisture_ign_k1|Alternative model for ignition probability (under development). For spread_calc_type = 8 or 9 (check! might only be 9). If there is no understory, then overall Et and PET is used for ignition moisture. Possibly replace with an AET with a fixed rooting depth, bec def in understory with shallow roots might overrepresent deficit (an imaginary understory) to represent moisture condition down there||3.8|related to how fuel load and fuel moisture are related to fire spread    
moisture_ign_k2|alternative model for ignition probability under development. for spread_calc_type = 8 or 9 (check! might only be 9)||0.27|related to how fuel load and fuel moisture are related to fire spread   
load_ign_k1|alternative model for ignition probability (under development)|||Currently not implemented pending evaluation of moisture ignition model    
load_ign_k2|alternative model for ignition probability (under development)|||Currently not implemented pending evaluation of moisture ignition model    
_**calc_fire_effects**_|**0=not coupled with fire effects, 1=calculate fire effects (should be standard)**. If set to 0 - fires spread, but do not change RHESSys variables||1    
include_wui|0 in general-not currently functional, in development for special cases as a flag to read in another grid that defines WUI|| 0   
fire_size_name|Number to assign to FireSizes*X*.txt filename.||0|May want to use when fire_write parameter is set to 1. [Additional Info](https://github.com/RHESSys/RHESSys/wiki/Information#fire-definition-file-parameter-fire_size_name)
_**wind_shift**_|shifts the wind direction distribution so the center is pi (splits the modes)||0|[Calculate with EstimateWindDistExample.R script](https://github.com/RHESSys/RHESSys/tree/develop/FIRE)    


[Back to top](https://github.com/RHESSys/RHESSys/wiki/Parameter-Definition-Files)   