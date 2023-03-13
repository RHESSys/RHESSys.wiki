(Ryan Bart)    

The Mediterranean Grassland Phenology Model (MGPM) was developed to simulate the phenology of California grasses that respond to precipitation at the beginning of the wet season (generally Fall) for green-up and senescence in the spring based on photoperiod and/or net primary production (NPP) cues. The model has been tested for California coastal grasses. It may also improve the representation of phenology for grasses in other Mediterranean regions as well as drought-deciduous shrubs, however it has not been tested in these systems (as of August 2017).    

For the MGPM, green-up is triggered when a running average of from the Growing Season Index (GSI) model exceeds a threshold epc.gsi_thresh, similar to the DYNAMIC phenology approach. However, to allow greenup during the Fall and Winter, the values for the GSI daylength multipliers, epc.gs_dayl_min & epc.gs_dayl_max, must to be lowered below the shortest day of the year so that daylength is always “on” (multiplier has a value of 1). The other multipliers (VPD, Temp and Soil moisture) can be set as needed.    

Sensenence has the option of being triggered by photoperiod day or using a NPP threshold. The NPP option triggers senescence when the wateryear day (WYD) is equal to or greater than a variable SENthr; which is derived from the following equation:    
〖SEN〗_thr=epc.gs_npp_slp*〖NPP〗_cum+epc.gs_npp_intercpt    
where NPPcum is the cumulative NPP from the beginning of the wateryear. If WYD does not exceed SENthr, the grasses remain in an active growing phase    


Vegetation parameters affecting MGPM:     
DROUGHT	epc.phenology_flag    
1		epc.gs_npp_on    
187		epc.gs_npp_slp    
197		epc.gs_npp_intercpt    
15		gs_ravg_days    

epc.phenology_flag – Phenology flag must be set to DROUGHT    
epc.gs_npp_on – Indicates whether the senescence portion of the drought phenology is turned on. A value of 1 causes senescence to be triggered when WYD exceeds a threshold (SENthr). A value of 0 turns off the NPP trigger and senescence is triggered on the day indicted by the parameter epc.day_leafoff (Note that epc.day_leafoff is based on calendar day, not WYD).    
epc.gs_npp_slp – slope of the NPPcum/SENthr relationship.    
epc.gs_npp_intercpt – intercept of the NPPcum/SENthr relationship.    
gs_ravg_days – The number of days the running average for soil water potential is cumulated.    


Addition notes for running grasses.    

When running grasses in California, the grasses need to be reset at the beginning of each wateryear to prevent carbon carry-over and mimic regrowth of the grasses from seed. This requires a redefine world at the beginning of each wateryear.     
	Worldfile – leafc stores should have no carbon, but leafc_store and leafc_transfer should have appropriate amount of carbon to be expressed.    


For more information, see:     
Bart RR, Tague CL, Dennison PE. Modeling annual grassland phenology along the central coast of California. Ecosphere, 8(7):e01875. http://dx.doi.org/10.1002/ecs2.1875
