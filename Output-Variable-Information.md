For convenience sake, there are some pre-combined variables available. As an example, see the different variables that have already been combined to produce some common variables of interest for Carbon below.    

For example, if you output **Total Carbon** at the **Basin** scale (by outputting _stratum.cs.totalc_ & _patch.totalc_ and combining them post processing), you are actually seeing the result of 36 variables added together. See the tables below to see what variables would make up Total Basin Carbon.    

Keep in mind that a desired output may be the combination of more than one variable and there may not be a pre-combined variable available, i.e. transpiration is actually the combination of two variables: transpiration_unsat_zone + transpiration_sat_zone. Or a pre-combined variable may include components you are not interested in. For example, you may want output for just Above Ground Biomass, however, the variable cs.total_plantc includes root carbon. So to get Above Ground Biomass, you would need to subtract all 9 root carbon pools from cs.total_plantc, or add all 13 leaf and stemwood carbon pools together (see table below for what variables make up aboveground and belowground carbon).    

Note - arithmetic expression and name reassignment are allowed at the Stratum/Patch/Zone levels, but not at the Basin level.    
So to get Above Ground Biomass at the **STRATUM** level (this would be agb for each stratum), you could include:    

    agb = cs.total_plantc - cs.frootc - cs.frootc_store - cs.frootc_transfer - 
          cs.live_crootc - cs.livecrootc_store - cs.livecrootc_transfer - 
          cs.dead_crootc - cs.deadcrootc_store - cs.deadcrootc_transfer    

in the Output Filter variable line, so that only the variable agb would be written to the output file.    
However, if you want Above Ground Biomass at the **BASIN** level, you would have to output each of those variables and compute agb post processing.
***


#### Total Stratum Carbon    
Total Carbon at the **Stratum** level: **_cs.totalc_**    
This variable combines above & below ground Coarse Woody Debris Carbon with all the variables that are added together to produce Total Plant Carbon (see below)         

Variables +|Variables +|Variables
|-------------|--------------|-------------|
cs.total_plantc | cwdc | cwdc_bg
        
     
#### Total Plant Carbon
Total _Plant_ Carbon at the **Stratum** level: _**cs.total_plantc**_     
This variable combines all of the aboveground and belowground variables listed below, so a user doesn't have to type out all 22 variables that make up total plant carbon & add them together)   

Aboveground Variables +|Belowground Variables
|---------------------------|---------------------------|
cpool | cs.frootc
cs.leafc | cs.frootc_store
cs.dead_leafc | cs.frootc_transfer
cs.leafc_store | cs.live_crootc
cs.leafc_transfer | cs.livecrootc_store
cs.gresp_transfer | cs.livecrootc_transfer
cs.gresp_store | cs.dead_crootc
cs.live_stemc | cs.deadcrootc_store
cs.livestemc_store | cs.deadcrootc_transfer
cs.livestemc_transfer
cs.dead_stemc | 
cs.deadstemc_store | 
cs.deadstemc_transfer

<br>



***
<br>

#### Total Patch Carbon    
Total Carbon at the **Patch** level: _**totalc**_    
(Soil Total C + Aboveground Litter Total C + Belowground Litter Total C)    
Note that soil_cs.totalc and litter.cs.totalc are themselves combinations of other variables - see tables below    

Variables +|Variables
|---------------|---------------|
soil_cs.totalc | litter_cs.totalc 
litter_cs.litr1c_bg | litter_cs.litr2c_bg 
litter_cs.litr3c_bg |litter_cs.litr4c_bg

<br> 

#### Total Soil Carbon    
**Patch** level _**soil_cs.totalc**_ 

Variables +|Variables
|---------------|---------------|
soil_cs.soil1c | soil_cs.soil2c
soil_cs.soil3c |soil_cs.soil4c

<br>

#### Total Litter Carbon
**Patch** level _**litter_cs.totalc**_     

Variables +|Variables
|---------------|---------------|
litter_cs.litr1c |litter_cs.litr2c
litter_cs.litr3c |litter_cs.litr4c

<br>

