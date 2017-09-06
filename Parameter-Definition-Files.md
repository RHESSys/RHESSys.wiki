Definition files (also sometimes referred to as default files) can be thought of as parameters describing typical soil, vegetation, and land use characteristics. The specific definition files that will be used, and the values used for each variable within those definition files, will vary depending on the project at hand.

As of RHESSys version 5.16, all parameter values included in a definition file will be read in and set by the precise parameter name labeling the value (as defined within RHESSys code), rather than by an expected order. In versions of the code prior to 5.16, RHESSys expects all definition file parameter values to be listed in the definition files, and they must be in a specific order, i.e. in soil def files, the value listed on the first line would correspond to the parameter _patch_default_ID_, the value listed on the second line would correspond to the parameter _theta_psi_curve_, etc…, regardless of the accuracy of the parameter name that labels that value. 

In RHESSys code after version 5.16 - the _label_ attached to a value, rather than the _order_ in which it occurs, is used to define the definition file parameter value. Therefore, inaccurate/misspelled parameter names in a definition file will be ignored by RHESSys code, and the default value set in the code will automatically be used for the mislabeled parameter.  

For example, the default vegetation parameter values within the code are set to an evergreen (conifer) vegetation type. The default value set in the code for the _direct radiation absorption coefficient_ (K_absorptance) parameter found within the vegetation definition file is 0.80. However, if you are running your model with a vegetation type of grass - you want the model to run with a K_absorptance value of 0.65. If the parameter name in your grass definition file for the _direct radiation absorption coefficient_ is not included or misspelled (i.e. K_apsorbtance rather than the correct spelling of K_absorptance - as has often found to be the case!), then the conifer tree default value for K_absorptance of 0.80 will be used rather than the 0.65 you want for grass.    

The default values defined in the code for each definition file parameter are listed below (note: within the RHESSys code - _vegetation_ default values are set to those for a _conifer_, _soil_ default values are set to those for the soil type _sandyloam_, _land use_ default values are set to _non-developed_, and _hillslope/zone_ default values are set to _general/standard_ values.) 



### Zones    

Variable Name|	Description|	Units| Default Value    
|-------|----------------------------|-----------|----------|
zone_default_ID| Identifier used by zone objects to indicate their zone definition files| unique value for each default file    
atm_trans_lapse_rate|	Lapse rate of atmospheric transmissivity with elevation|	1/metre    
dewpoint_lapse_rate|	Lapse rate of dewpoint with elevation|	º C /metre
max_effective_lai |Maximum effective lai to be used with lai temperature adjustment|	metres/metres
lapse_rate|	Temperature lapse rate with elevation|	º C /metre
pptmin|	Minimum precipitation to intiate cloud cover|	metres
sea_level_clear_sky_trans|	Sea level clear sky transmissivity|	range (0 - 1)
temcf|	Daylight average temperature coefficient|	dimensionless (0.212 if sine from assumed)
trans_coeff1|	Coefficients used in calculation of atm. transmissivity adjustment|	dimensionless
trans_coeff2|	Coefficients used in calculation of atm. transmissivity adjustment|	dimensionless
wind|	Wind speed|	metres / s
max_snow_temp|	Maximum temperature at which precip falls as snow|	º C
min_rain_temp|	Minimum temperature at which precip falls as rain|	º C
ndep_NO3|	Nitrogen depostion as NO3|	kg m-2 yr-1
lapse_rate_tmin**|	Minimum temperature lapse rate with elevation (defaults to lapse rate)|	º C/meter
lapse_rate_tmax**|	Maximum temperature lapse rate with elevation (defaults to lapse rate)|	º C/meter      
** optional parameters - if not included then default value set in code is used



### Soils

Variable Name| Description|Units    
----------------|----------------------------------|---------------    
patch_default_ID | Identifier used by patch objects to indicate their patch default files |	unique value for each default file
theta_psi_curve|	Choice of theta-psi curve|	1 or 2
Ksat_0|	Saturated hydraulic conductivity at surface|	metres/day
m|	Decay of saturated hydraulic conductivity with saturation deficit|	1/ (metre of water)
porosity_0|	Porosity at soil surface|	range (0 - 1)
porosity_decay|	Porosity scaling parameter with depth - porosity decays as|	1/metre
p3|	Van.G. parameter - should be renamed - only used if theta_psi_curve is 2;|	dimensionless
pore_size_index|	Soil pore size index|	dimensionless
psi_air_entry|	Soil air entry pressure|	metres of water
psi_max|	Maximum soil water tension, psi, >psi_air_entry|	metres of water
soil_depth|	Maximum soil depth|	metres
m_z|	Decay of saturated conductivity with actual soil depth. If porosity does not scale with depth then m_z should be m/porosity_0|	1/metres
detention_store_size|	Surface detention storage capacity|	metres of water
deltaZ|	Soil depth over which soil heat flux is computed - use 0 to ignore heat flux model|	metres
active_zone_z|	Active zone for potential exfiltration calculations - a large number will cause saturation deficit to be used|	metres
maximum_snow_energy_deficit|	Maximum degree day energy deficit accumulation for snowpack|	º C days
snow_water_capacity|	Snowpack water holding capacity|	metres of water
snow_light_ext_coef|	Radiation extinction coefficient through the snowpack - a high value will assume complete radiation absorption by snowpack|	dimensionless
snow_melt_Tcoef|	Temperature melt coefficient|	metres of water / º C
max_heat_capacity|	Maximum soil heat capacity - 0 will ignore heat flux model|	J/m3/º K
min_heat_capacity|	Minimum soil heat capacity - 0 will ignore heat flux model|	J/m3/º K
albedo|	Soil albedo|	range (0 - 1)
mobile_N_proportion|	The proportion of available N that can be leached i.e. % nitrate N that is temorary and should be replaced|	range (0 - 1)
N_decay_rate|	The decay rate of nitrogen throughout the profile|	kg N/m
sand|	Fraction of the soil that is sand, where sand + clay + silt must equal 1|	range (0 - 1)
clay|	Fraction of the soil that is clay, where sand + clay + silt must equal 1|	range (0 - 1)
silt|	Fraction of the soil that is silt, where sand + clay + silt must equal 1|	range (0 - 1)
sat_to_gw_coeff| the amount of water moving from the saturated store to the groundwater store; bypasses roots|%



### Landuse    

Variable Name| Description|Units    
----------------|----------------------------------|--------------- 
landuse_default_ID|	Identifier used by land use objects to indicate their land use default files|	unique value for each default file
irrigation|	Irrigation application rate|	m/m2/year
fertilizer_NO3|	Fertilizer input rate as NO3|	kg/m2/year
fertilizer_NH4|	Fertilizer input rate as NH4|	kg/m2/year
septic_NO3_load|	Septic tank NO3 load|	kg/m2/year
septic_water_load|	Septic tank water load|	m/m2/year
detention_store_size|	Detention pond storage size|




### Canopy Strata    

Variable Name| Description|Units    
----------------|----------------------------------|---------------
stratum_default_ID|	Identifier used by stratum objects to indicate their stratum default files|	unique value for each default file
K_absorptance|	Direct radiation absorption coefficient|	range (0 - 1)
K_reflectance|	Direct radiation reflection coefficient i.e albedo|	range (0 - 1)
K_transmittance|	Direct radiation transmittance coefficient|	range (0 - 1)
PAR_absorptance|	PAR radiation absorption coefficient|	range (0 - 1)
PAR_reflectance|	PAR radiation reflection coefficient i.e albedo|	range (0 - 1)
PAR_transmittance|	PAR radiation transmittance coefficient|	range (0 - 1)
epc.ext_coef|	Canopy light extinction coefficient|	range (0-1)
specific_rain_capacity|	Intercepted rain storage capacity per LAI|	metres / LAI
specific_snow_capacity|	Intercepted snow storage capacity per LAI|	metres / LAI
wind_attenuation_coef|	Wind speed attenuation through canopy (exponential decay)|	1/metres
ustar_overu|	If u*/u ratio is available for aerodynamic conductance computation the use; otherwise set to -999.9|	(metres/s) / (metres/s)
mrc.q10|	Q10 for maintenance respiration|	dimensionless
mrc.per_N|	Maintainance respiration per unit nitrogen|	Kg C / kg N / day
epc.gr_perc|	Percent of new carbon allocation that is lost to growth respiration|	range (0 - 1)
lai_stomatal_fraction|	Stomatal fraction|	range (0 - 1)
epc.flnr|	Ration Leaf nitrogen in Rubisco to leaf nitrogen|	Kg / kg
epc.ppfd_coef|	Shape parameter for APAR / conductance hyperbola curve|	s/metres2/micromol
epc.topt|	Optimum air temperature for stomatal conductance|	º C
epc.tmax|	Maximum air temperature for stomatal conductance|	º C
epc.tcoef|	Coefficient of temperature curve for stomatal conductance|	dimensionless
epc.psi_open|	Leaf water potential for full stomatal conductance|	Mpa
epc.psi_close|	Leaf water potential for complete stomatal closure|	Mpa
epc.vpd_open|	Vapour pressure deficit for full stomatal conductance|	Pa
epc.vpd_close|	Vapour pressure deficit for complete stomatal closure|	Pa
epc.gl_smax|	Maximum stomatal conductance|	metres / s
epc.gl_c|	Leaf-scale cuticular conductance|	metres/ s
gsurf_slope|	Slope of nonvascular conductance vs storage curve - use 0 for vascular strata|	dimensionless
gsurf_intercept|	Intercept for nonvascular conductance vs storage curve -|	dimensionless
epc.veg_type|	Vegetation type|	TREE or GRASS
epc.phenology_flag|	Phenology flag (currently must be static, not modeled)|	STATIC or DYNAMIC
epc.phenology_type|	Phenology type|	EVERGREEN or DECIDUOUS
epc.max_lai|	Maximum leaf area|	meters2 / kg C
epc.proj_sla|	Specific leaf area|	meters2 / kg C
epc.lai_ratio|	All-sided LAI / one-sided LAI ratio|	dimensionless
epc.proj_swa|	Specific wood area (i.e pai per kg C of stem biomass)|	1/kg C
epc.leaf_turnover|	Annual leaf turnover fraction|	range (0-1)
epc.day_leafon|	Start of growing season|	range(1-365)
epc.day_leafoff|	Beginning of leaf drop|	range(1-365)
epc.ndays_expand|	Number of days for leaf out period|	# days
epc.ndays_litfall|	Number of days for litterfall period|	# days
epc.leaf_cn|	Carbon:nitrogen ratio of leaves|	Kg C / kg N
epc.leaflitr_cn|	Carbon:nitrogen ratio of leaf litter after translocation|	Kg C / kg N
min_heat_capacity|	Maximum stratum heat capacity - 0 will ignore heat flux model|	J/m3/ºK
max_heat_capacity|	Minimum stratum heat capacity - 0 will ignore heat flux model|	J/m3/ ºK
epc.allocation_flag|	Carbon Allocation strategy|	Constant, Dickenson, Waring
epc.storage_transfer_prop|	Amount of this year's annual allocation to be used - value < 1.0 will maintain a carbon store for use in bad years	|range (0-1)
epc.froot_turnover|	Annual fine root turnover fraction (percent carbon per year)|	range (0-1)