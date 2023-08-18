### Any state variable in the RHESSys code can be output with an output filter    

# Output Filters    

1. [Hillslope](#hillslope-output)    
   * [Daily](#daily-hillslope-output)   
   * [Daily Growth](#daily-hillslope-growth-output)    
2. [Patch](#patch-output)    
   * [Daily](#daily-patch-output)    
   * [Daily Growth](#daily-patch-growth-output)    
3. [Canopy Stratum](https://github.com/RHESSys/RHESSys/wiki/Stratum-Output-Variables)

# Hillslope Output    
## Daily Hillslope Output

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

## Daily Hillslope Growth Output

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
abshd|           (kg/m3)| absolute humidity deficit 
dayl|            (s)|     daylength 
dayl_ravg|       (s)| 21 day running average of daylength 
pa|              (Pa)|    atmospheric pressure 
ppfd|            (umol/m2/s)| PAR photon flux density 
prcp|            (m)| precipitation                     
rootup_temp|        |   temperature multiplier for root N uptake 
swavgfd|         (W/m2)|  daylight average shortwave flux 
swabs|           (W/m2)|  canopy absorbed shortwave flux 
swtrans|         (W/m2)|  transmitted shortwave flux 
temp_mult|       (DIM)| runningsavg temperature for decomp (NEW) 
tmax|            (deg C)| daily maximum air temperature 
tmin|            (deg C)| daily minimum air temperature 
tmin_ravg|       (def C)| 21 day running avg of daily min air temperature 
tavg|            (deg C)| daily average air temperature 
tday|            (deg C)| daylight average air temperature 
tnight|          (deg C)| nightime average air temperature 
tnightmax|       (deg C)| nighttime maximum air temperature 
tsoil|           (deg C)| daily soil temperature, avg, top 10 cm 
tsoil_avg|       |        avg soil temp over the branching period 
tsoil_sum|       (deg C)| daily summation of soil temp     (NEW) 
tnight_max|      (deg C)| nighttime max average air temperature 
vpd|             (Pa)|    vapor pressure deficit 
vpd_ravg|        (Pa)| 21 day running average of vpd 
vpd_day|	(Pa)|    vapor pressure deficit during day time hours 
vpd_night|	(Pa)|    vapor pressure deficit during night time hours

***

[Back to top](#output-filters)    

# Patch Output    
* [Daily](#daily-patch-output)    
* [Daily Growth](#daily-patch-growth-output)    
* [Rooting Zone](#rooting-zone-patch-substructure)    
* [Surface Hydrology](#surface-hydrology)    
* [Snowpack](#snowpack)    
* [Forest Floor](#forest-floor)    
* [Soil/Litter Carbon/Nitrogen](#soil-litter-carbon-nitrogen)    
* [Soil Carbon](#soil-carbon)

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|          
acc_year_trans|          m water|      
base_flow|               m water |
cap_rise|                m water / day |
tmp|                     diagnostic variable - open units |
daily_fire_litter_turnover|                      (DIM) 0-1 |
delta_rain_stored|       m water|      
delta_snow_stored|       m water|      
detention_store|         m water|      
effective_lai|           avg of strata m^2/m^2|        
evaporation|             m  water|
evaporation_surf|        m  water|
family_horizon|          angle (theta) from flat to family horizon in radians| 
family_pct_cover|        0 - 1| pct of patch family covered by patch 
ga|                      m/s| 
ga_final|                m/s| 
gasnow|                  m/s| 
gasnow_final|            m/s| 
gw_drainage|             m/day| 
gw_drainage_hourly|      m/day|  
hourly_rz_drainage|      m water|  
hourly_unsat_drainage|   m water|  
hourly_subsur2stream_flow|       m water| 
hourly_sur2stream_flow|   m water|  
hourly_stream_flow|      m water| 
interim_sat|             m|
stream_gamma|            meters**2/day|        
Kdown_direct|            Kj/(m^2*day)| 
Kup_direct|              Kj/(m^2*day)| 
Kdown_diffuse|           Kj/(m^2*day)| 
Kup_diffuse|             Kj/(m^2*day)| 
Kdown_direct_final|      Kj/(m^2*day)| 
Kup_direct_final|        Kj/(m^2*day)| 
Kdown_diffuse_final|     Kj/(m^2*day)| 
Kup_diffuse_final|       Kj/(m^2*day)| 
Ldown|   Kj/(m^2*day)| 
Ldown_night| 	 Kj/(m^2*day)| 
Ldown_day|		 Kj/(m^2*day)| 
Ldown_final|     Kj/(m^2*day)| 
Ldown_final_night|	 Kj/(m^2*day)| 
Ldown_final_day|	 Kj/(m^2*day)| 
Kdown_direct_ovund|      |
Kup_direct_ovund|      |
Kdown_diffuse_ovund|      |
Kup_diffuse_ovund|      |
Kdown_direct_und|      |
Kup_direct_und|      |
Kdown_diffuse_und|      |
Kup_diffuse_und|      |
Kdown_direct_bare|      |
Kup_direct_bare|      |
Kdown_diffuse_bare|      |
Kup_diffuse_bare|      |
Kstar_canopy|                    Kj/(m^2*day)| 
Kstar_canopy_final|      Kj/(m^2*day)| 
LE_canopy|   Kj/(m^2*day)|      
LE_canopy_final|   Kj/(m^2*day)|        
LE_soil|          Kj/(m^2*day)| 
Kstar_soil|                      Kj/(m^2*day)| 
Kdown_direct_subcanopy|          Kj/(m^2*day)| 
Kdown_diffuse_subcanopy|                 Kj/(m^2*day)| 
Ksat_vertical|           meters/day|   
lna|                     unitless|     
lai|                     unitless|     
Lup_soil|                Kj/(m^2*day)| 
Lup|            		 Kj/(m^2*day)|
Lstar_canopy|            Kj/(m^2*day)| 
Lstar_canopy_night|      Kj/(m^2*day)| 
Lstar_canopy_day|        Kj/(m^2*day)| 
Lstar_snow|              Kj/(m^2*day)| 
Lstar_snow_night|        Kj/(m^2*day)| 
Lstar_snow_day|          Kj/(m^2*day)| 
Lstar_soil|              Kj/(m^2*day)| 
Lstar_soil_night|        Kj/(m^2*day)| 
Lstar_soil_day|          Kj/(m^2*day)| 
Lstar_pond|              Kj/(m^2*day)| 
Lstar_pond_night|        Kj/(m^2*day)| 
Lstar_pond_day|          Kj/(m^2*day)| 
Ldown_subcanopy|         Kj/(m^2*day)| 
m|               m^-1| 
m_z|             m^-1| 
original_m|              m^-1| 
PAR_direct|              umol/(m^2*day)|       
PAR_diffuse|             umol/(m^2*day)|       
PAR_direct_final|        umol/(m^2*day)|       
PAR_diffuse_final|       umol(m^2*day)|        
PH|                      DIM| 
potential_cap_rise|      m water/ day| 
potential_exfiltration|  m water/ day| 
potential_evaporation|   m water/ day| 
psi|                     MPa|          
psi_max_veg|  MPa| 
Qin_total|                       m /day|       
Qout_total|                      m /day|       
Qin|                     m /day|       
Qout|                    m /day|       
streamflow|              m /day|       
streamflow_DOC|          kgC/m2/day|   
streamflow_DON|          kgN/m2/day|   
streamflow_NO3|          kg/m2/day|    
streamflow_NH4|          kg/m2/day|    
road_cut_depth|          m| 
rain_throughfall|        m water|      
recharge|        m water|      
return_flow|             m water|      
snow_throughfall|        m water|      
rain_throughfall_24hours|        m water| used for 24 hours accumulated throughfall   
rain_throughfall_final|  m water|      
NO3_throughfall|         kg/m2 day| 
NO3_throughfall_final|   kg/m2 day| 
rain_stored|             m water|      
total_water_in|		 m water| 
slope|                   degrees|              
S|                       m/m|          
sat_zone_storage|        m water|      
snow_redist_scale|       multiplier|   
std|                     m water|      
theta_std|                       m water|      
surface_NO3|             kg/m2|        
streamNO3_from_surface|  kg/m2|        
streamNO3_from_sub|      kg/m2|       
surface_NH4|             kg/m2|        
grazing_Closs|           kgC/m2|       
grazing_mean_nc|         ratio N:Co|   
fertilizer_NO3_in|          kg/m2|        
fertilizer_NH4_in|          kg/m2|        
fertilizer_NO3|          kg/m2|        
fertilizer_NH4|          kg/m2|        
surface_DOC_Qin_total|   kgC/m2 day|   
surface_DOC_Qout_total|  kgC/m2 day|   
surface_DON_Qin_total|   kgN/m2 day|   
surface_DON_Qout_total|  kgN/m2 day|   
surface_DOC_Qin|         kgC/m2 day|   
surface_DOC_Qout|        kgC/m2 day|   
surface_DON_Qin|         kgN/m2 day|   
surface_DON_Qout|        kgN/m2 day|   
surface_NH4_Qin|         kg/m2 day|    
surface_NH4_Qout|        kg/m2 day|    
surface_NO3_Qin|         kg/m2 day|    
surface_NO3_Qout|        kg/m2 day|    
surface_ns_leach|        kg/m2 day|    
surface_Qin|             m day|        
surface_Qout|            m day|        
surface_DON|             kgN/m2|       
surface_DOC|             kgC/m2|       
infiltration_excess|     m water|      
snow_throughfall_final|  m water|      
snow_melt|               m water|      
snow_stored|             m water|      
surface_flow|            m water|      
surface_heat_flux|       kJ|           
transpiration_sat_zone|  m water|      
transpiration_unsat_zone|        m water|      
exfiltration_sat_zone|   m water|      
exfiltration_unsat_zone| m water|      
unsat_drainage|          m water|      
PET|             m water|      
PE|              m water|      
precip_with_assim|     m water| 
rz_drainage|             m water|      
wind|                    m/s|          
wind_final|              m/s|          
windsnow|                m/s|          
windsnow_final|          m/s|          
ustar|                   m/s|          
ustar_final|             m/s|          
wilting_point|           m| 
overstory_fraction|      0-1| 
trans_reduc_perc|        0-1|
overland_flow|           m/s| 
T_canopy|                deg C| 
T_canopy_final|          deg C| 
rz_transfer|             m water|      
unsat_transfer|          m water|      
sat_transfer|            m water|   

[Back to top](#output-filters)

#### Patch: Rooting Zone Patch Substructure

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|  
rootzone.field_capacity	| |
rootzone.potential_sat	| |
rootzone.sat	| |
rootzone.unsat	| |
rootzone.depth	| |
rootzone.preday_depth	| |
rootzone.S	| | 
rootzone.T |	decrees C | 

#### Patch: Reservoir

Variable Name|Units|Description
|--------------------|---------------------------|-----------------| 
month_max_storage	|  m3 | 
min_storage	|  m3 |  
min_outflow	|  m3/day | 
initial_storage	| m3 |  

#### Patch: Fire Water

Variable Name|Units|Description
|--------------------|---------------------------|-----------------| 
fire.pet	| mm |
fire.et	| mm |
fire.understory_et	| mm |
fire.understory_pet	| mm |

#### Patch: Surface Hydrology

Variable Name|Units|Description
|--------------------|---------------------------|-----------------| 
drainage_type	| unitless 1=stream, 0=land, 2=road |
water_balance	| meters water | 
delta_snowpack	| meters | 
delta_canopy_storage	| meters water | 
deltaS	| meters water |
evap_potential	| Joules |
field_capacity	| meters water |
percent_soil_water_unfrozen	| 0-1 |
preday_snow_stored	| meters water |
preday_detention_store	| meters water |
preday_rain_stored	| meters water |
preday_snowpack	| meters water |
preday_sat_deficit	| meters water |
preday_sat_deficit_z	| meters |
sat_deficit	| meters water |
sat_deficit_z	| meters |
*transmissivity_profile	| array (m/day) |
preday_unsat_storage	| meters water |
preday_rz_storage	| meters water |
unsat_storage	| meters water |
rz_storage	| meters water |
unsat_zone_volume	| meters water |

[Back to top](#output-filters)

#### Patch: Snowpack

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
snowpack.APAR_direct	| umol/(m2*day) |
snowpack.APAR_diffuse	| umol(m2*day) |
snowpack.energy_deficit	| degree days |
snowpack.evaporation	| m water |
snowpack.ga	| m/s |
snowpack.gap_fraction	| unitless |
snowpack.height	| meters |
snowpack.Kstar_direct	| Kj/(m2*day) |
snowpack.Kstar_diffuse	| Kj/(m2*day) |
snowpack.K_reflectance	| unitless 0-1 |
snowpack.K_absorptance	| unitless 0-2 |
snowpack.PAR_reflectance	| unitless 0-3 |
snowpack.PAR_absorptance	| unitless 0-4 |
snowpack.surface_age	| days |
snowpack.sublimation	| m water |
snowpack.T	| degrees C |
snowpack.water_depth	| m water |
snowpack.water_equivalent_depth	| m water |
snowpack.overstory_fraction	| percent |
snowpack.overstory_height	| m |
snowpack.Rnet	| net SW+LW radiation in Kj/m2/d |
snowpack.Q_LE	| latent heat exchange with atmos in KJ/m2/d |
snowpack.Q_H	| sensible heat flux in KJ/m2/d |
snowpack.Q_rain	| rain sdvective heat flux in KJ/m2/d |
snowpack.Q_melt	| net input for melt in KJ/m2/d |

#### Patch: Forest Floor

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
surface_Tday	| dec C |
surface_Tnight	| dec C |
soil_height	| m relative to surface |
gsurf	| m/s |
stability_correction	| Dimensionless |
Tday_surface_offset	| deg C |
Tday_surface_offset_final	| deg C |
Tsoil	| deg C |

#### Patch: Soil Litter Carbon Nitrogen

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
burn	| 0-1 % burned |
net_plant_psn	| kgC/m2 net carbon flux into patch |
preday_totalc	| kgC/m2 total carbon |
totalc	| kgC/m2 total carbon |
carbon_balance	| kgC/m2 |
preday_totaln	| kgC/m2 total nitrogen |
totaln	| kgC/m2 total nitrogen |
nitrogen_balance	| kgC/m2 |
satzone_nitrate	| kgN/m2 saturated zone |

#### Patch: Soil Carbon

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
soil_cs.frootc |	 (kgC/m2)    | total soil fine root C
soil_cs.DOC	| (kgC/m2)  | DOC
soil_cs.DOC_Qin |	(kgC/m2/day)  | DON
soil_cs.DOC_Qout |	(kgC/m2/day)  | DON
soil_cs.DOC_Qin_total | (kgC/m2/day)  | DON
soil_cs.DOC_Qout_total |	(kgC/m2/day)  | DON
soil_cs.totalc	| (kgC/m2)  | total soil  C
soil_cs.soil_cpool | (kgC/m2) | temporary soil carbon pool 
soil_cs.soil1c	| (kgC/m2) | microbial recycling pool C (fast) 
soil_cs.soil2c	| (kgC/m2) | microbial recycling pool C (medium) 
soil_cs.soil3c	| (kgC/m2) | microbial recycling pool C (slow) 
soil_cs.soil4c	| (kgC/m2) | recalcitrant SOM C (humus, slowest) 
soil_cs.soil1c_hr_snk	| (kgC/m2) | SUM of fast microbial respiration 
soil_cs.soil2c_hr_snk	| (kgC/m2) | SUM of medium microbial respiration 
soil_cs.soil3c_hr_snk	| (kgC/m2) | SUM of slow microbial respiration 
soil_cs.soil4c_hr_snk	| (kgC/m2) | SUM of recalcitrant SOM respiration 

#### Patch: Soil Nitrogen

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
soil_ns.nlimit	                         |  DIM (0 or 1) |
soil_ns.fract_potential_immob	                              | DIM (0-1) |
soil_ns.fract_potential_uptake	                              | DIM (0-1) |
soil_ns.totaln	         | (kgN/m2) total soil  N    |
soil_ns.soil_npool	      | (kgN/m2) | temporary soil nitrogen pool    
soil_ns.DON	            | (kgN/m2) | DON 
soil_ns.DON_Qin	     | (kgM/m2/day) | DON 
soil_ns.DON_Qout	    | (kgN/m2/day) | DON 
soil_ns.DON_Qin_total	       | (kgN/m2/day) | DON 
soil_ns.DON_Qout_total	      | (kgN/m2/day) | DON 
soil_ns.soil1n	          | (kgN/m2) | microbial recycling pool N (fast) 
soil_ns.soil2n	          | (kgN/m2) | microbial recycling pool N (medium) 
soil_ns.soil3n	          | (kgN/m2) | microbial recycling pool N (slow) 
soil_ns.soil4n	          | (kgN/m2) | recalcitrant SOM N (humus, slowest) 
soil_ns.sminn	           | (kgN/m2) | soil mineral N 
soil_ns.nitrate	          | (kgN/m2) | soil mineral N in nitrate form 
soil_ns.NO3_Qin_total	             | (kgN/m2/day) | soil mineral N output 
soil_ns.NO3_Qout_total	            | (kgN/m2/day) | soil mineral N input 
soil_ns.NO3_Qin	             | (kgN/m2/day) | soil mineral N output 
soil_ns.NO3_Qout	            | (kgN/m2/day) | soil mineral N input 
soil_ns.NH4_Qin	             | (kgN/m2/day) | soil mineral N output 
soil_ns.NH4_Qout	            | (kgN/m2/day) | soil mineral N input 
soil_ns.NH4_Qin_total	             | (kgN/m2/day) | soil mineral N output 
soil_ns.NH4_Qout_total	            | (kgN/m2/day) | soil mineral N input 
soil_ns.leach	            | (kgN/m2) | soil mineral N input 
soil_ns.nfix_src	        | (kgN/m2) | SUM of biological N fixation 
soil_ns.ndep_src	        | (kgN/m2) | SUM of N deposition inputs 
soil_ns.nleached_snk	    | (kgN/m2) | SUM of N leached 
soil_ns.nvolatilized_snk	 | (kgN/m2) | SUM of N lost to volatilization 

#### Patch: Litter

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
litter.cover_fraction	                  | 0-1 | 
litter.depth	                   | m |
litter.density	                 | m/kgC |
litter.rain_stored	             | m |
litter.NO3_stored	| kg/m2 |
litter.gsurf	| | 
litter.proj_pai	| |
litter.rain_capacity	| |
litter.gl_c	                                           | m/s | 
litter.gsurf_slope	                                    | (DIM) |
litter.gsurf_intercept	                                | m/s |
litter.moist_coef	                                     | m/kg | 
litter.T	               | degress C |

#### Patch: Litter Carbon

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
litter_cs.totalc		| (kgC/m2) | total litter C
litter_cs.litr1c	         | (kgC/m2) | litter labile C 
litter_cs.litr2c	         | (kgC/m2) | litter unshielded cellulose C 
litter_cs.litr3c	         | (kgC/m2) | litter shielded cellulose C 
litter_cs.litr4c	         | (kgC/m2) | litter lignin C 
litter_cs.litr1c_hr_snk	     | (kgC/m2) | SUM of labile litr microbial resp 
litter_cs.litr2c_hr_snk	     | (kgC/m2) | SUM of cellulose litr microbial resp 
litter_cs.litr4c_hr_snk	     | (kgC/m2) | SUM of lignin litr microbial resp 
litter_cs.fire_snk	          | (kgC/m2) | SUM of losses due to fire 
litter_cs.t_scalar	    | (DIM) | tempertaure scalar for decomposition 
litter_cs.w_scalar	    | (DIM) | tempertaure scalar for decomposition 

#### Patch: Litter Nitrogen

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
litter_ns.totaln	  | (kgN/m2) | total litter N 
litter_ns.litr1n	          | (kgN/m2) | litter labile N 
litter_ns.litr2n	          | (kgN/m2) | litter unshielded cellulose N 
litter_ns.litr3n	          | (kgN/m2) | litter shielded cellulose N 
litter_ns.litr4n	          | (kgN/m2) | litter lignin N 
litter_ns.fire_snk	          | (kgC/m2) | SUM of losses due to fire 

#### Patch Carbon Daily Fluxes
#### _Patch:_ _Dissolved Organic Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.do_litr1c_loss	|     (kgC/m2/day) 	|       labile DOC loss 
cdf.do_litr2c_loss	 |    (kgC/m2/day) 	 |      cellulose DOC loss 
cdf.do_litr3c_loss	 |   (kgC/m2/day) 	  |     shielded cellulose DOC loss 
cdf.do_litr4c_loss	 |    (kgC/m2/day) 	   |    lignan DOC loss 
cdf.do_soil1c_loss	  |     (kgC/m2/day) 	    |   fast soil carbon DOC loss 
cdf.do_soil2c_loss	   |    (kgC/m2/day) 	     |  medium soil DOC loss 
cdf.do_soil3c_loss	    |   (kgC/m2/day) 	      | slow DOC loss 
cdf.do_soil4c_loss	     |  (kgC/m2/day) 	       |recalcitrant DOC loss 
cdf.total_DOC_loss	      | (kgC/m2/day) 	|
cdf.DOC_to_gw	       |(kgC/m2/day) 	|

#### _Patch:_ _Potential Decomp Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.plitr1c_loss	|         (kgC/m2/d) | microbial assim. of labile lit 	
cdf.plitr2c_loss	|         (kgC/m2/d) | microbial assim. of cellulose lit 	
cdf.plitr3c_loss	|         (kgC/m2/d) | microbial assim. of shielded cellulose lit 	
cdf.plitr4c_loss	|         (kgC/m2/d) | microbial assim. of lignin lit 	
cdf.psoil1c_loss	|          (kgC/m2/d) | fast microbial recycling 	
cdf.psoil2c_loss	|         (kgC/m2/d) | slow microbial recycling 	
cdf.psoil3c_loss	|         (kgC/m2/d) | release of shielded cellulose 	
cdf.psoil4c_loss	|         (kgC/m2/d) | recalcitrant SOM formation 	
cdf.kl4	                |  (1/day) | rate constant for lignin litter decomp 
cdf.decomp_w_scalar	|  | (0-1) soil moisture scalar on decomp 
cdf.decomp_t_scalar	|  | (0-1) temperature scalar on decomp 

#### _Patch:_ _Daily Turnover Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.leafc_to_litr1c	|   (kgC/m2/d) | leaf litfall (labile) 
cdf.leafc_to_litr2c	|   (kgC/m2/d) | leaf litfall (cell., unshielded) 
cdf.leafc_to_litr3c	|   (kgC/m2/d) | leaf litfall (cell., shielded) 
cdf.leafc_to_litr4c	|   (kgC/m2/d) | leaf litfall (lignin) 
cdf.frootc_to_litr1c	|  (kgC/m2/d) | froot litfall (labile) 
cdf.frootc_to_litr2c	|  (kgC/m2/d) | froot litfall (cell., unshielded) 
cdf.frootc_to_litr3c	|  (kgC/m2/d) | froot litfall (cell., shielded) 
cdf.frootc_to_litr4c	|  (kgC/m2/d) | froot litfall (lignin) 
cdf.litr1c_to_soil1c	|  (kgC/m2/d) | microbial assim. of labile lit 
cdf.litr2c_to_soil2c	|  (kgC/m2/d) | microbial assim. of cellulose lit 
cdf.litr3c_to_litr2c	|  (kgC/m2/d) | release of shielded cellulose 
cdf.litr4c_to_soil3c	|  (kgC/m2/d) | microbial assim. of lignin lit 
cdf.soil1c_to_soil2c	|  (kgC/m2/d) | fast microbial recycling 
cdf.soil2c_to_soil3c	|  (kgC/m2/d) | slow microbial recycling 
cdf.soil3c_to_soil4c	|  (kgC/m2/d) | recalcitrant SOM formation 
cdf.cwdc_to_litr2c	|    (kgC/m2/d) | CWD to unshielded cellulose litter 
cdf.cwdc_to_litr3c	|    (kgC/m2/d) | CWD to shielded cellulose litter 
cdf.cwdc_to_litr4c	|    (kgC/m2/d) | CWD to lignin litter 

#### _Patch:_ _Daily Heterotroph Respiration Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.litr1c_hr	  |        (kgC/m2/d) | labile litter respiration 
cdf.litr2c_hr	  |        (kgC/m2/d) | unshielded cellulose litter resp 
cdf.litr3c_hr	  |        (kgC/m2/d) | cellulose litter resp 
cdf.litr4c_hr	  |        (kgC/m2/d) | lignin litter respiration 
cdf.soil1c_hr	  |        (kgC/m2/d) | fast microbial recycling resp 
cdf.soil2c_hr	  |        (kgC/m2/d) | medium microbial recycling resp 
cdf.soil3c_hr	  |        (kgC/m2/d) | slow microbial recycling resp 
cdf.soil4c_hr	  |        (kgC/m2/d) | recalcitrant SOM respiration 

#### _Patch:_ _Daily MORTALITY Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.m_leafc_to_litr1c	  |      (kgC/m2/d) | leaf to labile c
cdf.m_leafc_to_litr2c	  |      (kgC/m2/d) | leaf to unshielded cell. 
cdf.m_leafc_to_litr3c	  |      (kgC/m2/d) | leaf to shielded cell. 
cdf.m_leafc_to_litr4c	  |      (kgC/m2/d) | leaf to lignin 
cdf.m_frootc_to_litr1c	  |     (kgC/m2/d) | froot to labile 
cdf.m_frootc_to_litr2c	  |     (kgC/m2/d) | froot to un shielded cell. 
cdf.m_frootc_to_litr3c	  |     (kgC/m2/d) | froot to shielded cell. 
cdf.m_frootc_to_litr4c	  |     (kgC/m2/d) | froot to lignin 
cdf.m_leafc_store_to_litr1c |	  (kgC/m2/d) | leaf store to labile 
cdf.m_frootc_store_to_litr1c |	  (kgC/m2/d) | froot store to labile 
cdf.m_livestemc_store_to_litr1c |	  (kgC/m2/d) | live stem store to labile 
cdf.m_deadstemc_store_to_litr1c	|   (kgC/m2/d) |  dead stem store to labile
cdf.m_livecrootc_store_to_litr1c |	  (kgC/m2/d) | live coarse root store to labile 
cdf.m_deadcrootc_store_to_litr1c |	  (kgC/m2/d) | dead coarse root store to labile 
cdf.m_leafc_transfer_to_litr1c	 | (kgC/m2/d) | leaf transfer to labile 
cdf.m_frootc_transfer_to_litr1c	 | (kgC/m2/d) | froot transfer to labile 
cdf.m_livestemc_transfer_to_litr1c |	  (kgC/m2/d) | live stem transfer to labile 
cdf.m_deadstemc_transfer_to_litr1c |	  (kgC/m2/d) | dead stem transfer to labile 
cdf.m_livecrootc_transfer_to_litr1c |	  (kgC/m2/d) | live coarse root transfer to labile 
cdf.m_deadcrootc_transfer_to_litr1c |	  (kgC/m2/d) | dead coarse root transfer to labile 
cdf.m_gresp_store_to_litr1c	    |   (kgC/m2/d) | 
cdf.m_gresp_transfer_to_litr1c	    |  (kgC/m2/d) | 

#### _Patch:_ _Fire Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.m_litr1c_to_atmos	  |      (kgC/m2) | labile to atmosphere 
cdf.m_litr2c_to_atmos	  |      (kgC/m2) | unshielded cellulose to atmosphere 
cdf.m_litr3c_to_atmos	  |      (kgC/m2) | shielded cellulose to atmosphere 
cdf.m_litr4c_to_atmos	  |      (kgC/m2) | lignin to atmosphere 
cdf.m_soil1c_to_atmos	  |      (kgC/m2) | microbial recycling pool to atmosphere 
cdf.m_soil2c_to_atmos	  |      (kgC/m2) | microbial recycling pool to atmosphere 
cdf.m_soil3c_to_atmos	  |      (kgC/m2) | microbial recycling pool to atmosphere 
cdf.m_soil4c_to_atmos	  |      (kgC/m2) | microbial recycling pool to atmosphere 

#### Patch Nitrogen Daily Fluxes
#### _Patch:_ _Dissolved Organic Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.do_litr1n_loss	       | (kgN/m2/day) | labile DON loss 
ndf.do_litr2n_loss	       | (kgN/m2/day) | cellulose DON loss 
ndf.do_litr3n_loss	       | (kgN/m2/day) | shielded cellulose DON loss 
ndf.do_litr4n_loss	       | (kgN/m2/day) | lignan DON loss 
ndf.do_soil1n_loss	       | (kgN/m2/day) | fast soil DON loss 
ndf.do_soil2n_loss	       | (kgN/m2/day) | medium soil DON loss 
ndf.do_soil3n_loss	       | (kgN/m2/day) | slow DON loss 
ndf.do_soil4n_loss	       | (kgN/m2/day) | recalcitrant DON loss 
ndf.total_DON_loss	       | (kgN/m2/day) | 
ndf.DON_to_gw	    | (kgN/m2/day) | 

#### _Patch:_ _Potential Decomp Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.mineralized	          | (kgN/m2/d) | total mineralized N 
ndf.potential_immob	  | (kgN/m2/d) | potential immobilized N 
ndf.net_mineralized	  | (kgN/m2/d) | net mineralization 

#### _Patch:_ _Potential Mineralization_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.pmnf_l1s1	            | (kgN/m2/d) | microbial assim. of labile lit 
ndf.pmnf_l2s2	            | (kgN/m2/d) | microbial assim. of cellulose lit 
ndf.pmnf_l3l2	            | (kgN/m2/d) | microbial assim. of cellulose lit 
ndf.pmnf_l4s3	            | (kgN/m2/d) | microbial assim. of lignin lit 
ndf.pmnf_s1s2	            | (kgN/m2/d) | fast microbial recycling 
ndf.pmnf_s2s3	            | (kgN/m2/d) | slow microbial recycling 
ndf.pmnf_s3s4	            | (kgN/m2/d) | recalcitrant SOM formation 
ndf.pmnf_s4	            | (kgN/m2/d) | recalcitrant SOM decay 

#### _Patch:_ _Daily Turnover Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.leafn_to_litr1n	   | (kgN/m2/d) | leaf litfall labile 
ndf.leafn_to_litr2n	   | (kgN/m2/d) | leaf litfall unshielded cellulose 
ndf.leafn_to_litr3n	   | (kgN/m2/d) | leaf litfall shielded cellulose 
ndf.leafn_to_litr4n	   | (kgN/m2/d) | leaf litfall lignin 
ndf.frootn_to_litr1n	  | (kgN/m2/d) | froot litfall labile 
ndf.frootn_to_litr2n	  | (kgN/m2/d) | froot litfall unshielded cellulose 
ndf.frootn_to_litr3n	  | (kgN/m2/d) | froot litfall shielded cellulose 
ndf.frootn_to_litr4n	  | (kgN/m2/d) |froot litfall lignin 
ndf.litr1n_to_soil1n	  | (kgN/m2/d) | microbial assim. of labile N 
ndf.litr2n_to_soil2n	  | (kgN/m2/d) | microbial assim. of cellulose N 
ndf.litr4n_to_soil3n	  | (kgN/m2/d) | microbial assim. of lignin N 
ndf.litr3n_to_litr2n	  | (kgN/m2/d) | release of shielded cellulose N 
ndf.soil1n_to_soil2n	  | (kgN/m2/d) | fast microbial recycling 
ndf.soil2n_to_soil3n	  | (kgN/m2/d) | slow microbial recycling 
ndf.soil3n_to_soil4n	  | (kgN/m2/d) | formation of recalcitrant SOM N 
ndf.cwdn_to_litr2n	  | (kgN/m2/d) | CWD to unshielded cellulose N 
ndf.cwdn_to_litr3n	  |  (kgN/m2/d) | CWD to shielded cellulose N 
ndf.cwdn_to_litr4n	  |  (kgN/m2/d) | CWD to lignin N 

#### _Patch:_ _Daily N Immobilization & Mineralization Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.plant_potential_ndemand	  | (kgN/m2/d) | potential N demand from plants              
ndf.plant_avail_uptake	  | (kgN/m2/d) | available N uptake from plants           
ndf.sminn_to_soil1n_l1	  | (kgN/m2/d) | N immob. between litr1 and soil1 
ndf.sminn_to_soil2n_l2	  | (kgN/m2/d) | N immob. between litr2 and soil2 
ndf.sminn_to_soil2n_l3	  | (kgN/m2/d) | N immob. between litr3 and soil2 
ndf.sminn_to_soil3n_l4	  | (kgN/m2/d) | N immob. between litr4 and soil3 
ndf.sminn_to_soil2n_s1	  | (kgN/m2/d) | N immob. between soil1 and soil2 
ndf.sminn_to_soil3n_s2	  | (kgN/m2/d) | N immob. between soil2 and soil3 
ndf.sminn_to_soil4n_s3	  | (kgN/m2/d) | N immob. between soil3 and soil4 
ndf.sminn_to_npool	      | (kgN/m2/d) | N mineralized to plant pool uptake 
ndf.soil4n_to_sminn	     | (kgN/m2/d) | N from soil4 to mineral pool 
ndf.sminn_to_nitrate	     |  (kgN/m2/d) | nitrification  

#### _Patch:_ _Daily N Mortality Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.m_leafn_to_litr1n	        | (kgN/m2/d) | leaf to labile 
ndf.m_leafn_to_litr2n	        | (kgN/m2/d) | leaf to unshielded cell. 
ndf.m_leafn_to_litr3n	        | (kgN/m2/d) | leaf to shielded cell. 
ndf.m_leafn_to_litr4n	        | (kgN/m2/d) | leaf to lignin 
ndf.m_frootn_to_litr1n	       | (kgN/m2/d) | froot to labile 
ndf.m_frootn_to_litr2n	       | (kgN/m2/d) | froot to un shielded cell. 
ndf.m_frootn_to_litr3n	       | (kgN/m2/d) | froot to shielded cell. 
ndf.m_frootn_to_litr4n	       | (kgN/m2/d) | froot to lignin 
ndf.m_livestemn_to_litr1n	   | (kgN/m2/d) | live stem to labile 
ndf.m_livecrootn_to_litr1n	   | (kgN/m2/d) | live coarse root to labile 
ndf.m_leafn_store_to_litr1n	  | (kgN/m2/d) | leaf store to labile 
ndf.m_frootn_store_to_litr1n	  | (kgN/m2/d) | froot store to labile 
ndf.m_livestemn_store_to_litr1n	  | (kgN/m2/d) | live stem store to labile 
ndf.m_deadstemn_store_to_litr1n	  | (kgN/m2/d) | dead stem store to labile 
ndf.m_livecrootn_store_to_litr1n	  | (kgN/m2/d) | live noarse root store to labile 
ndf.m_deadcrootn_store_to_litr1n	  | (kgN/m2/d) | dead noarse root store to labile 
ndf.m_leafn_transfer_to_litr1n	  | (kgN/m2/d) | leaf transfer to labile 
ndf.m_frootn_transfer_to_litr1n	  | (kgN/m2/d) | froot transfer to labile 
ndf.m_livestemn_transfer_to_litr1n	  | (kgN/m2/d) | live stem transfer to labile 
ndf.m_deadstemn_transfer_to_litr1n	  | (kgN/m2/d) | dead stem transfer to labile 
ndf.m_livecrootn_transfer_to_litr1n	  | (kgN/m2/d) | live coarse root transfer to labile 
ndf.m_deadcrootn_transfer_to_litr1n	  | (kgN/m2/d) | dead coarse root transfer to labile 
ndf.m_retransn_to_litr1n	          |  (kgN/m2/d) |  

#### _Patch:_ _Denitrification (volatilization)_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.sminn_to_nvol	            |     (kgN/ms/d)  | 
ndf.denitrif	                    |     (kgN/m2/day)  | 

#### _Patch:_ _Daily N Sources and Sinks_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.ndep_to_sminn	     | (kgN/m2/d) | deposition to soil min N pool 
ndf.nfix_to_sminn	              | (kgN/m2/d) | biological n fixation 
ndf.N_to_gw	         | (kgN/m2/day) | loss due to leaching to gw 

#### _Patch:_ _Fire Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.m_litr1n_to_atmos	        | (kgN/m2) | labile to atmosphere 
ndf.m_litr2n_to_atmos	        | (kgN/m2) | unshielded cellulose to atmosphere 
ndf.m_litr3n_to_atmos	        | (kgN/m2) | shielded cellulose to atmosphere 
ndf.m_litr4n_to_atmos	        | (kgN/m2) | lignin to atmosphere 
ndf.m_soil1n_to_atmos	        | (kgN/m2) | microbial recycling pool to atmosphere 
ndf.m_soil2n_to_atmos	        | (kgN/m2) | microbial recycling pool to atmosphere 
ndf.m_soil3n_to_atmos	        | (kgN/m2) | microbial recycling pool to atmosphere 
ndf.m_soil4n_to_atmos	        | (kgN/m2) | microbial recycling pool to atmosphere 


## Canopy Stratum Output   
(for level name use _stratum_)

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|    
veg_parm_ID| numeric| Unique ID # for veg type - used in default file    
APAR_direct|    (umol photon/m2*day)| 
APAR_diffuse|     |                                   
cover_fraction|     |
dC13|            |% discrimination of C13
T_canopy|   deg C| 
evaporation|                                     meters/day|   
ga|                                              m/s|          
gap_fraction|                                    unitless|     
gs|                                              m/s|          
potential_gs_sunlit|                             m/s|          
potential_gs_shade|                              m/s|          
gs_sunlit|                                       m/s|          
gs_shade|                                        m/s|          
gsurf|                                           m/s|          
gxylem|                                          m/s|          
gplant_sunlit|                                   m/s|          
gplant_shade|                                    m/s|          
Kstar_potential_both|                            Kj/(m2*day)|  
Kstar_direct|                                    Kj/(m2*day)|  
Kstar_diffuse|                                   Kj/(m2*day)|  
Lstar|                                           Kj/(m2*day)|  
Lstar_night|					 Kj/(m2*day)|  
Lstar_day|					 Kj/(m2*day)|  
NO3_stored|                                      kg/m2|        
PAR_after_reflection|                            (umol photon/m2*day)| 
ppfd_sunlit|                      (umol/m2/s)| PAR photon flux density 
ppfd_shade|                       (umol/m2/s)| PAR photon flux density 
potential_evaporation|                            meters/day|  
rain_stored|                                      meters|      
snow_stored|                                      meters|      
sublimation|                                      meters|      
surface_heat_flux|                                kJ/day|      
PET|                                              m water/day| 
PE|                                               m water/day| 
transpiration_unsat_zone|                         m water/day| 
transpiration_sat_zone|                           m water/day| 
wind|                                             1/meters|     
canopy_drip|      |

#### Stratum: Nitrogen State Variables (including sums for sources and sinks)

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ns.nlimit |	           (0-1) | 0 is not limited on that day 
ns.preday_totaln |	    (kgN/m2) | previous days plant nitrogen total 
ns.totaln |	           (kgN/m2)  | plant nitrogen total 
ns.npool |	            (kgN/m2) | temporary plant N pool 
ns.leafn |	            (kgN/m2) | leaf N 
ns.dead_leafn	|       (kgN/m2) | standing dead leaf N for grasses 
ns.live_stemn	|       (kgN/m2) | live stem N 
ns.dead_stemn	|       (kgN/m2) | dead stem N 
ns.live_crootn	|      (kgN/m2) | live coarse root N 
ns.dead_crootn	|      (kgN/m2) | dead coarse root N 
ns.frootn	|           (kgN/m2) | fine root N 
ns.retransn	|         (kgN/m2) | retranslocated N 
ns.leafn_transfer | 	       (kgN/m2) | leaf C to be allocated from last season 
ns.livestemn_transfer	|  (kgN/m2) | live stemwood C to be allocated from last season 
ns.deadstemn_transfer	|   (kgN/m2) | dead stemwood C to be allocated from last season 
ns.livecrootn_transfer	|  (kgN/m2) | live coarse root C to be allocated from last season     ns.deadcrootn_transfer	| (kgN/m2) | dead coarse root C to be allocated from last season 
ns.frootn_transfer	|      (kgN/m2) | leaf C to be allocated from last season 
ns.leafn_store	      | (kgN/m2) | stored leaf N stored from year's growth 
ns.livestemn_store	|   (kgN/m2) | live stemwood C stored from this years growth 
ns.deadstemn_store	|  (kgN/m2) | dead stemwood C  stored from this years growth
ns.livecrootn_store	| (kgN/m2) | live coarse root C  stored from this years growth
ns.deadcrootn_store	| (kgN/m2) | dead coarse root C  stored from this years growth
ns.frootn_store	     | (kgN/m2) | fine root N  stored from this years growth 
ns.cwdn	            | (kgN/m2) | coarse woody debris N
ns.fire_snk	    |    (kgC/m2) | SUM of nitrogen loss due to fire 

#### Stratum: struct phenology_struct

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
phen.leaflitfallc	  | (kgC/m2) | current growth year leaflitter carbon 
phen.leaflitfallc_wstress | (kgC/m2) | accumulated leaf drop due to water stress for that year 
phen.leaflitfalln	  | (kgN/m2) | current growth year leaflitter nitrogen 
phen.leafretransn	  | (kgN/m2) | current growth year leaf N retranslocation 
phen.frootlitfallc	  | (kgC/m2) | current growth year leaflitter carbon 
phen.frootlitfalln	  | (kgN/m2) | current growth year leaflitter nitrogen 
phen.daily_allocation	     | (DIM) | signal to allocate when set to 1 
phen.gsi	              | (0 to 1) | growing season phenology index 
phen.annual_allocation	     | (DIM) | signal to allocate when set to 1 
phen.expand_startday	        | (yday) | yearday of first leaf growth 
phen.litfall_startday	        | (yday) | yearday of litterfall growth 
phen.expand_stopday	        | (yday) | yearday of last leaf growth 
phen.litfall_stopday	        | (yday) | yearday of last litterfall growth 
phen.litfall_nppstart	        | (yday) | yearday of litterfall for drought deciduous 
phen.ngrowthdays	  | (days) | days between onday and next offday 
phen.nretdays	     | (days) | days between allocations 
phen.gwseasonday	  | (day) | day within the growing season 
phen.lfseasonday	  | (day) | day within litter fall period 
phen.pheno_flag	  | (0 or 1) | flag to prevent green-up more than once per year in drought/dynamic mode 

#### Stratum: Ecophysiological Variables

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
epv.height	| meters |       
epv.all_pai	         | (DIM) | all-sided plant area index 
epv.proj_pai	        | (DIM) | projected plant area index 
epv.all_lai	         | (DIM) | live all-sided leaf area index 
epv.proj_lai	        | (DIM) | live projected leaf area index 
epv.proj_sla_sunlit	        | (DIM) | live projected leaf area index 
epv.proj_sla_shade	        | (DIM) | live projected leaf area index 
epv.proj_lai_sunlit	        | (DIM) | live projected leaf area index 
epv.proj_lai_shade	        | (DIM) | live projected leaf area index 
epv.max_proj_lai	    | (DIM) | this year's max growing season LAI 
epv.prev_leafcalloc	  | (kgC/m2/y) | last year's leaf C allocation 
epv.canopy_w	        | (kgH2O/m2) | water store on canopy 
epv.psi	             | (MPa) | water potential of soil and leaves 
epv.psi_ravg	             | (MPa) | water potential of soil and leaves 
epv.wstress_days	     | | # of days in which water stress occurs 
epv.crit_vwc	        | (m/m) | water content at stomatal closure 
epv.min_vwc	        | (m/m) | this growing season minimum water content 
epv.max_fparabs	     | (DIM) | maximum fraction of PAR absorbed 
epv.leafon	             | (flag) | binary flag, leaves on=1, not on=0 
epv.day_livestem_turnover	  | (kgC/m2/day) | livestem turnover to dead wood 
epv.day_livecroot_turnover	  | (kgC/m2/day) | livestem turnover to dead wood 
epv.day_deadleaf_turnover	  | (kgC/m2/day) | dead grass turnover to soil 

#### Stratum: Carbon Daily Fluxes

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.fcroot	  | 0-1 | 
cdf.fleaf	  | 0-1 | 
cdf.froot	  | 0-1 | 
cdf.fwood	  | 0-1 | 

#### _Stratum:_ _Gross PSN Input_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.added_carbon | (kgC/m2) | carbon added due to resprouting, height adjustments to prevent > 100 cover
cdf.assim_sunlit | (umol/m2/s per leaf) | 
cdf.assim_shade	 | (umol/m2/s  per leaf) | 
cdf.psn_to_cpool	    | (kgC/m2/d) | gross photosynthesis (GPP) 
cdf.potential_psn_to_cpool	    | (kgC/m2/d) | potential gross photosynthesis 
cdf.DOC_to_gw	    | (kgC/m2/day) | 
cdf.trans_sunlit	 | (m/m2/s) |  
cdf.trans_shade	  | (m/m2/s ) |

#### _Stratum:_ _Daily Phenology Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.leafc_to_deadleafc	      | (kgC/m2/d) | standing dead grass accumulation 
cdf.leafc_store_to_leafc	    | (kgC/m2/d) | leaf expansion 
cdf.frootc_store_to_frootc	  | (kgC/m2/d) | froot expansion 

#### _Stratum:_ _Phenology Fluxes from Transfer Pool_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.leafc_transfer_to_leafc	           | (kgC/m2/d) | 
cdf.frootc_transfer_to_frootc	         | (kgC/m2/d) | 
cdf.livestemc_transfer_to_livestemc	   | (kgC/m2/d) | 
cdf.deadstemc_transfer_to_deadstemc	   | (kgC/m2/d) | 
cdf.livecrootc_transfer_to_livecrootc	 | (kgC/m2/d) | 
cdf.deadcrootc_transfer_to_deadcrootc	 | (kgC/m2/d) | 

#### _Stratum:_ _Daily Growth Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.cpool_to_leafc	                | (kgC/m2/d) | 
cdf.cpool_to_leafc_store	        | (kgC/m2/d) | 
cdf.cpool_to_frootc	               | (kgC/m2/d) |
cdf.cpool_to_frootc_store	       | (kgC/m2/d) | 
cdf.cpool_to_livestemc	            | (kgC/m2/d) | 
cdf.cpool_to_livestemc_store	    | (kgC/m2/d) |
cdf.cpool_to_deadstemc	            | (kgC/m2/d) | 
cdf.cpool_to_deadstemc_store	    | (kgC/m2/d) |
cdf.cpool_to_livecrootc	           | (kgC/m2/d) | 
cdf.cpool_to_livecrootc_store	   | (kgC/m2/d) | 
cdf.cpool_to_deadcrootc	           | (kgC/m2/d) | 
cdf.cpool_to_deadcrootc_store	   | (kgC/m2/d) | 
cdf.cpool_to_gresp_store	        | (kgC/m2/d) | 
cdf.actual_C_growth	    | (kgC/m2) | total C used for growth 

#### _Stratum:_ _Annual Turnover of Storage to Transfer Pools_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.leafc_store_to_leafc_transfer	            | (kgC/m2/d) | 
cdf.frootc_store_to_frootc_transfer	          | (kgC/m2/d) | 
cdf.livestemc_store_to_livestemc_transfer	     | (kgC/m2/d) | 
cdf.deadstemc_store_to_deadstemc_transfer	     | (kgC/m2/d) |
cdf.livecrootc_store_to_livecrootc_transfer	  | (kgC/m2/d) | 
cdf.deadcrootc_store_to_deadcrootc_transfer	  | (kgC/m2/d) | 
cdf.gresp_store_to_gresp_transfer	          | (kgC/m2/d) | 
cdf.carbohydrate_transfer				 | (kg/m2/day) | 
cdf.storage_transfer_prop				 | 0-1 |  

#### _Stratum:_ _Turnover of Live Wood to Dead Wood_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.livestemc_to_deadstemc	         | (kgC/m2/d) | 
cdf.livecrootc_to_deadcrootc	       | (kgC/m2/d) |

#### _Stratum:_ _Daily Autotroph Respiration Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.leaf_day_mr	      | (kgC/m2/d) | day leaf maintenance respiration 
cdf.leaf_night_mr	    | (kgC/m2/d) | night leaf maintenance respiration 
cdf.froot_mr	         | (kgC/m2/d) | froot maintenance respiration 
cdf.livestem_mr	     | (kgC/m2/d) | live stem maintenance respiration 
cdf.livecroot_mr	    | (kgC/m2/d) | live croot maint. respiration 
cdf.total_mr	        | (kgC/m2/d) | total maintenance respiration 

#### _Stratum:_ _Daily Growth Respiration Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cdf.cpool_leaf_gr	                 | (kgC/m2/d) | 
cdf.transfer_leaf_gr	              | (kgC/m2/d) |
cdf.cpool_froot_gr	                | (kgC/m2/d) | 
cdf.transfer_froot_gr	             | (kgC/m2/d) | 
cdf.cpool_livestem_gr	             | (kgC/m2/d) |
cdf.transfer_livestem_gr	          | (kgC/m2/d) | 
cdf.cpool_deadstem_gr	             | (kgC/m2/d) | 
cdf.transfer_deadstem_gr	          | (kgC/m2/d) |
cdf.cpool_livecroot_gr	            | (kgC/m2/d) | 
cdf.transfer_livecroot_gr	         | (kgC/m2/d) | 
cdf.cpool_deadcroot_gr	            | (kgC/m2/d) |
cdf.transfer_deadcroot_gr	         | (kgC/m2/d) | 
cdf.transfer_gr	        | (kgC/m2/d) |
cdf.total_gr	        | (kgC/m2/d) |

#### Daily Nitrogen Flux Variables
#### _Stratum:_ _Daily Flux to Plant Pool_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.sminn_to_npool	   | (kgN/m2/d) | plant N uptake 

#### _Stratum:_ _Daily Phenology Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.leafn_to_deadleafn	      | (kgN/m2/d) | standing dead grass accumulation 
ndf.leafn_store_to_leafn	    | (kgN/m2/d) | leaf expansion N 
ndf.frootn_store_to_frootn	  | (kgN/m2/d) | fine root expansion N 

#### _Stratum:_ _Phenology Fluxes from Transfer Pool_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.leafn_transfer_to_leafn	            | (kgN/m2/d) | 
ndf.frootn_transfer_to_frootn	          | (kgN/m2/d) | 
ndf.livestemn_transfer_to_livestemn	    | (kgN/m2/d) | 
ndf.deadstemn_transfer_to_deadstemn	    | (kgN/m2/d) | 
ndf.livecrootn_transfer_to_livecrootn	  | (kgN/m2/d) | 
ndf.deadcrootn_transfer_to_deadcrootn	  | (kgN/m2/d) |

#### _Stratum:_ _Daily Growth Fluxes_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.potential_N_uptake	  | (kgN/m2) | potential uptake from soil 
ndf.actual_N_uptake	  | (kgN/m2) | potential uptake from soil 
ndf.retransn_to_npool	              | (kgN/m2/d) | 
ndf.npool_to_leafn	                 | (kgN/m2/d) | 
ndf.npool_to_leafn_store	         | (kgN/m2/d) |
ndf.npool_to_frootn	                | (kgN/m2/d) | 
ndf.npool_to_frootn_store	        | (kgN/m2/d) |
ndf.npool_to_livestemn	             | (kgN/m2/d) | 
ndf.npool_to_livestemn_store	     | (kgN/m2/d) |
ndf.npool_to_deadstemn	             | (kgN/m2/d) |
ndf.npool_to_deadstemn_store	     | (kgN/m2/d) | 
ndf.npool_to_livecrootn	            | (kgN/m2/d) | 
ndf.npool_to_livecrootn_store	    | (kgN/m2/d) | 
ndf.npool_to_deadcrootn	            | (kgN/m2/d) | 
ndf.npool_to_deadcrootn_store	    | (kgN/m2/d) | 

#### _Stratum:_ _Annual Turnover of Storage to Transfer_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.leafn_store_to_leafn_transfer	            | (kgN/m2/d) | 
ndf.frootn_store_to_frootn_transfer	          | (kgN/m2/d) | 
ndf.livestemn_store_to_livestemn_transfer	    | (kgN/m2/d) | 
ndf.deadstemn_store_to_deadstemn_transfer	    | (kgN/m2/d) |
ndf.livecrootn_store_to_livecrootn_transfer	  | (kgN/m2/d) | 
ndf.deadcrootn_store_to_deadcrootn_transfer	  | (kgN/m2/d) | 
ndf.carbohydrate_transfer				 | (kgN/m2/day) | 

#### _Stratum:_ _Turnover of Live Wood to Dead Wood, with retranslocation_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
ndf.livestemn_to_deadstemn	         | (kgN/m2/d) | 
ndf.livestemn_to_retransn	          | (kgN/m2/d) | 
ndf.livecrootn_to_deadcrootn	       | (kgN/m2/d) |
ndf.livecrootn_to_retransn	        | (kgN/m2/d) | 

#### Stratum: Carbon State Variables (including sums for sources and sinks)

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cs.num_resprout	  | (num years) | running index of years of resprouting 
cs.age	  | (num years) | 
cs.mortality_fract	    |   |percentage lost to carbonhydrate storage mortality this year 
cs.preday_totalc	    | (kgC/m2) | previous days plant carbon total 
cs.totalc	           | (kgC/m2) | total vegetation biomass as carbon (including roots) 
cs.net_psn	          | (kgC/m2)  | net photosynthesis (psn-respiration) 
cs.nppcum	          | (kgC/m2) | cumulative daily npp (net_psn) 
cs.cpool	          | (kgC/m2) | temporary plant C pool 
cs.availc	          | (kgC/m2) | plant C from photosynthesis available for growth
cs.leafc	          | (kgC/m2) | leaf C 
cs.leafc_age1	          | (kgC/m2) | leaf C in first year leaves 
cs.leafc_age2	            | (kgC/m2) | leaf C in older leaves 
cs.stem_density	  |    | number per m2   
cs.dead_leafc	       | (kgC/m2) | standing dead leaf C for grasses 
cs.live_stemc	       | (kgC/m2) | live stem C 
cs.dead_stemc	       | (kgC/m2) | dead stem C 
cs.live_crootc	      | (kgC/m2) | live coarse root C 
cs.dead_crootc	      | (kgC/m2) | dead coarse root C 
cs.frootc	           | (kgC/m2) | fine root C 
cs.leafc_transfer	       | (kgC/m2) | leaf C to be allocated from last season 
cs.livestemc_transfer	  | (kgC/m2) | live stemwood C to be allocated from last season 
cs.deadstemc_transfer	  | (kgC/m2) | dead stemwood C to be allocated from last season 
cs.livecrootc_transfer	 | (kgC/m2) | live coarse root C to be allocated from last season 
cs.deadcrootc_transfer	 | (kgC/m2) | dead coarse root C to be allocated from last season 
cs.frootc_transfer	      | (kgC/m2) | leaf C to be allocated from last season 
cs.gresp_transfer	     | (kgC/m2) | growth respiration C to be allocated from last season
cs.leafc_store	      | (kgC/m2) | stored leaf C stored from year's growth 
cs.livestemc_store	  | (kgC/m2) | live stemwood C stored from this years growth 
cs.deadstemc_store	  | (kgC/m2) | dead stemwood C  stored from this years growth
cs.livecrootc_store	 | (kgC/m2) | live coarse root C  stored from this years growth
cs.deadcrootc_store	 | (kgC/m2) | dead coarse root C  stored from this years growth
cs.frootc_store	     | (kgC/m2) | fine root C  stored from this years growth 
cs.gresp_store	     | (kgC/m2) | growth respiration C stored from this years growth 
cs.cwdc	            | (kgC/m2) | coarse woody debris C

#### _Stratum:_ _Sink for Respiration and Fire Losses_

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cs.gpsn_src	        | (kgC/m2) | SUM of gross PSN carbon inputs 
cs.fire_snk	        | (kgC/m2) | SUM of carbon loss due to fire 
cs.leaf_mr_snk	       | (kgC/m2) | SUM of leaf maint resp 
cs.leaf_gr_snk	       | (kgC/m2) | SUM of leaf growth resp 
cs.froot_mr_snk	      | (kgC/m2) | SUM of fine root maint resp 
cs.froot_gr_snk	      | (kgC/m2) | SUM of fine root growth resp 
cs.livestem_mr_snk	   | (kgC/m2) | SUM of live stem maint resp 
cs.livestem_gr_snk	   | (kgC/m2) | SUM of live stem growth resp 
cs.deadstem_gr_snk	   | (kgC/m2) | SUM of dead stem growth resp 
cs.livecroot_mr_snk	  | (kgC/m2) | SUM of live coarse root maint resp 
cs.livecroot_gr_snk	  | (kgC/m2) | SUM of live coarse root growth resp 
cs.deadcroot_gr_snk	  | (kgC/m2) | SUM of dead coarse root growth resp 
cs.Tacc	      | degrees C | temperature during growth/acclimation period 

#### _Stratum:_ Fire Effects

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
fe.m_cwdc_to_atmos | | 
fe.m_cwdn_to_atmos | | 
fe.canopy_target_height | | 
fe.canopy_target_height_u_prop | | 
fe.canopy_target_prop_mort | | 
fe.canopy_target_prop_mort_consumed | | 
fe.canopy_target_prop_mort_u_component | | 
fe.canopy_target_prop_mort_o_component | | 
fe.canopy_target_prop_c_consumed | | 
fe.canopy_target_prop_c_remain | | 
fe.canopy_target_prop_c_remain_adjusted | | 
fe.canopy_target_prop_c_remain_adjusted_leafc | | 
fe.canopy_subtarget_height | | 
fe.canopy_subtarget_height_u_prop | | 
fe.canopy_subtarget_prop_mort  | | 
fe.canopy_subtarget_prop_mort_consumed | | 
fe.canopy_subtarget_prop_c_consumed | | 
fe.canopy_subtarget_c | | 
fe.understory_c_consumed | | 
