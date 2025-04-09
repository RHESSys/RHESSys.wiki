## Canopy Stratum **OUTPUT FILTER** variables     
(for output filter _level_ name stratum)    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    

These are output variables available with an _OUTPUT FILTER_: when **-of OutputFilterFileName.yml** is used on the command line.    

    ℹ️ Output Filters give the user more control and more options over desired output.    
    Only limited predetermined (legacy/_STANDARD_) stratum output variables are generated when the -c command line option is used rather than 
    the -of command line option.    
    Only one command line output option can be used in a RHESSys run - either:    
    **Output Filter output (-of command line option)** (RECOMMENDED)     
    OR    
    legacy/_Standard_ output (-b, -h, -z, -p, -c command line options)  
Name reassignment can be used in the output filter at the stratum level in order to simplify output names for user convenience, i.e.    
lai=epv.proj_lai    

* [Yearly Output](#yearly-stratum-output-variables)    
* [Monthly Output](#monthly-stratum-output-variables)    
* [Daily Output](#daily-stratum-output-variables)

# Yearly Stratum Output Variables    

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|     
lai ||
gpsn ||
resp ||
totalc ||
total_plantc ||
totaln ||
total_plantn ||
cpool ||
lwp ||
height ||
minNSC ||
fe_prop_c_consumed ||fire effects output
fe_prop_c_mortality ||fire effects output
fe_prop_c_mortality_leaf ||fire effects output
length ||    

[Back to top](#canopy-stratum-output-filter-variables)     


# Monthly Stratum output variables    
Variable Name|Units|Description
|--------------------|---------------------------|-----------------|     
resp|kgC/m2  |  respiration
gpsn |kgC/m2 | gross photosynthesis
lai |m2/m2| leaf area index
lwp |  | leaf water potential
minNSC |  | minimum Non Structural Carbohydrate
stemc |  | stem carbon
rootc |  | root carbon
leafc |  | leaf carbon
totalc |  | total amount of carbon stored in the ecosystem, including both live vegetation components (plantc) and non-living organic matter such as litter and woody debris
total_plantc ||
cpool | |    
totaln |  | total nitrogen
total_plantn
height |  | height
fe_prop_c_consumed | |fire effects output
fe_prop_c_mortality | |fire effects output
fe_prop_c_mortality_leaf | |fire effects output
length | |

[Back to top](#canopy-stratum-output-filter-variables) 

# Daily Stratum output variables   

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

[Back to top](#canopy-stratum-output-filter-variables)      


**Stratum Substructures**    
The following variables require the substructure prefix as part of the variable name.
For example, variables in the Ecophysiological substructure require the prefix _epv._ before the variable name, i.e. vegetation height = _epv.height_

#### Stratum: Rooting Zone Substructure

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

[Back to top](#canopy-stratum-output-filter-variables)    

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


[Back to top](#canopy-stratum-output-filter-variables)    

#### Stratum: Ecophysiological Variables

Variable Name|Units|Description|Notes
|--------------------|---------------------------|-----------------|---------|
epv.height	| meters |       
epv.all_pai	         | (DIM) | all-sided plant area index 
epv.proj_pai	        | (DIM) | projected plant area index 
epv.all_lai	         | (DIM) | live all-sided leaf area index 
epv.proj_lai	        | (DIM) | live projected leaf area index |when aggregated to basin level, results are same for patch/stratum     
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


[Back to top](#canopy-stratum-output-filter-variables)     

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

[Back to top](#canopy-stratum-output-filter-variables)    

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

[Back to top](#canopy-stratum-output-filter-variables)    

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

[Back to top](#canopy-stratum-output-filter-variables)     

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


[Back to top](#canopy-stratum-output-filter-variables)     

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

[Back to top](#canopy-stratum-output-filter-variables)    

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


[Back to top](#canopy-stratum-output-filter-variables)     


#### Stratum: Carbon State Variables (including sums for sources and sinks)    
   

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
cs.num_resprout	  | (num years) | running index of years of resprouting 
cs. age	  | (num years) | 
cs.mortality_fract	    |   |percentage lost to carbonhydrate storage mortality this year 
cs.preday_totalc	    | (kgC/m2) | previous days plant carbon total 
cs.totalc	           | (kgC/m2) |  total amount of carbon stored in the ecosystem, including both live vegetation components (plantc) and non-living organic matter such as litter and woody debris; [variables that make up totalc](https://github.com/RHESSys/RHESSys/wiki/Output-Variable-Information#total-stratum-carbon)         
cs.total_plantc | (kgC/m2) | total carbon of the plant only; [variables that make up total_plantc](https://github.com/RHESSys/RHESSys/wiki/Output-Variable-Information#total-plant-carbon)       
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


[Back to top](#canopy-stratum-output-filter-variables)     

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

[Back to top](#canopy-stratum-output-filter-variables) 