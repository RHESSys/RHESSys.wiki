To generate Fire Effects model output:    
* On the command line include -f    
* In the TEC file include: print_yearly_on & print_yearly_growth_on    

This with generate 2 output files for annual results:    
* Fire.yearly    
* Grow_fire.yearly    

## Fire Yearly Output    
(to see the right side of the table, use slider bar under table)    
RHESSys Output Abbreviation| Description| Units| Accumulate to yearly| Notes    
|------------|------|---|------|----------------------------|    
m_cwdc_to_atmos| flux| kg/m2| sum(annual)
m_cwdn_to_atmos| flux| kg/m2| sum(annual)
canopy_target_height| overstory target height| m| no change| canopy_target[0].epv.height
canopy_target_height_u_prop| proportion of target canopy attributed to understory| %| sum/12month| can calculated indirectly from canopy_target_height
canopy_target_prop_mort| proportion of carbon mortality in the target canopy| %| sum/12month| canopy_target[0].defaults[0][0].understory_mort * pspread
canopy_target_prop_mort_consumed| proportion of target canopy mortality consumed| %| sum/12month| canopy_target[0].defaults[0][0].consumption * canopy_target[0].fe.canopy_target_prop_mort
canopy_target_prop_mort_u_component| adjust canopy_target_prop_mort to only account for understory component| %| sum/12month| canopy_target[0].fe.canopy_target_prop_mort * canopy_target[0].fe.canopy_target_height_u_prop
canopy_target_prop_mort_o_component| proportion of target canopy mortality| %| sum/12month| based on amount of understory consumed and account for target canopy height allocation
canopy_target_prop_c_consumed| proportion of total target canopy carbon that is consumed by fire| %| sum/12month| fe.canopy_target_prop_mort * canopy_target[0].fe.canopy_target_prop_mort_consumed
canopy_target_prop_c_remain| proportion of total target canopy carbon that is killed but remains as litter| %| sum/12month| canopy_target[0].fe.canopy_target_prop_mort - canopy_target[0].fe.canopy_target_prop_c_consumed
canopy_target_prop_c_remain_adjusted| adjust canopy target prop c remain, due to mortality run twice| %| sum/12month
canopy_target_prop_c_remain_adjusted_leafc| adjust the leafc transfer and leaf storage not killed by fire| %| sum/12month
canopy_subtarget_height| next lowest height| m| no change
canopy_subtarget_height_u_prop| proportion of subtarget canopy attributed to understory| %| sum/12month
canopy_subtarget_prop_mort| proportion of carbon mortality in the subtarget canopy| %| sum/12month canopy_target[0].fe.canopy_subtarget_prop_mort * canopy_target[0].fe.canopy_subtarget_height_u_prop
canopy_subtarget_prop_mort_consumed| proportion of subtarget canopy mortality consumed| %| sum/12month| canopy_target[0].defaults[0][0].consumption * canopy_target[0].fe.canopy_subtarget_prop_mort
canopy_subtarget_prop_c_consumed| proportion of subtarget canopy carbon consumed| %| sum/12month|
canopy_target[0].fe.canopy_subtarget_prop_mort *
canopy_target[0].fe.canopy_subtarget_prop_mort_consumed
canopy_subtarget_c| carbon pool in subtarget| kg/m2| no change
understory_c_consumed| flux| understory carbon consumed| kg/m2| sum(annual)    

## Fire Yearly Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year| |    
basinID| |    
hillID| |    
zoneID| |    
patchID| |    
stratumID| |    
proj_lai| |    
leafc| |    
leafn| |    
frootc| |    
frootn| |    
stemc| |    
stemn| |    
cwdc| |    
cwdn| |    
psn| |    
cpool| |    
mortfract| |

