* Changes made to Nitrogen cycling   
New parameter added to soil def file: nitrif_parm_smax    
parameter added for peak root_zone.S for nitrification - this was hard coded - now soil default nitrif_parm_smax set to previous value, and put retransn into npool 

* **Changes effecting vegetation growth**:    
a) Changes made to the _combined_ allocation strategy to not deplete leaf allocation when stressed    
b) made root depth density dependent on stem density (as with height)    
c) changed annual allocation to use storage based on the need to maintain leaf growth NOT leaf biomass    
d) drought stress mortality removes stem density     

> epc.max_storage_percent must be greater than 0.1 (some where between 0.2 and 0.3 is probably right)    
> epc.cpool_mort_fract must definitiely be less than epc.max_storage_percent and probably best at less than 0.05 ...0.01 would be a good guess    
> epc.min_percent_leafg should be less than 0.01 but probably closer to 0.001    
> epc.min_leaf_carbon should be small probably 0.01 or less    
   

**Roots**:    
epc.root_distrib_parm - to account for the use of stem_density in the equation - value is now 18 which is higher to adjust for stem density and return to approximate value from Arora and Boer paper  
Root depths - if root depth (if there is root carbon) is too fast or too big, check:     
epc.root_growth_direction - increases faster rates of increase in root depth    
epc.root_distrib_parm - increases reduces root depth per carbon       

 



* **Vegetation Carbon Starvation/Mortality**: Carbon starvation mortality is now always on by default ([Committed April 13, 2020](https://github.com/RHESSys/RHESSys/commit/b827dc5fa484f0cf6368404a6fd4c63286d89394#diff-53b3af065f117984e5b6ad3a68a11a7b)). Previously, carbon starvation mortality was only turned on with the command line option -vmort. Now, to run the model without carbon starvation morality (so it behaves as it did with the old code) add the command line option **-vmort_off**.    
Changes: vegetation definition file    
**epc.cpool_mort_fract** (_new parameter added_ - the threshold cpool/total biomass below which mortality occurs) default value set to 0.001 (so not triggering carbon starvation mortality until cpool/total_biomass < that that value). A higher value may result in more dieback early that that would reduce overall crashing.    
**epc.storage_transfer_prop** (amount of net photosynthesis that has to be sent to cpool to maintain it) default value set to 0.7 (it was 1.0) - must now allocate to cpool by default.   
When trees die will now be sensitive to these parameters.   
    * **Notes**: This value may need to be lower - start by trying a really low epc.storage_transfer_prop - say 0.4 and make sure that works - this will probably result in a pretty slow growing tree - raising it a bit may reduce early overall crashing. If running with an overstory & understory canopy, you may need to keep reducing the value for epc.storage_transfer_prop until you get a relatively stable overstory - except during drought years where you would expect some dieback.   
    * This change to carbon starvation mortality will likely require some re-spinning up - or in a spun up worldfile change cpool so that it has some carbon in it  (say 10% of total biomass) - if you don't do that your trees may die as soon as the model starts - if the original spun up worldfile didn't allocate enough carbon to cpool.   
   
* **Horizons**: check added in [construct_zone](https://github.com/RHESSys/RHESSys/commit/43b79fe2d5086df88dc82430f52722899755bc44#diff-53b3af065f117984e5b6ad3a68a11a7b) code - so that if horizon input values are negative they are interpreted internally by RHESSys as zero    
