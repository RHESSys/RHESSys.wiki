By William Burke & Naomi Tague
edited by and contributed to by Janet Choate

1. [About](#rhessys-multiscale-rhessys-msr)    
2. [How It Works](#how-it-works)    
3. [How to use](https://github.com/RHESSys/RHESSys/wiki/MSR-application)    
4. [Characterization in RHESSys](#characterization-in-rhessys)    
5. [Logic](#multiscale-routing-logic-in-rhessys)    
6. [Root Access](#multiscale-routing-in-rhessys--root-access)    
    [Equations](#terms)    
    [Internal Loop Mechanics (RZ &amp; UNSAT)](#internal-loop-mechanics-rz--unsat)    
7. [Shading](#multiscale-routing-in-rhessys--shading)    
8. [Thinning and Fire](#multiscale-routing-in-rhessys--thinning-and-fire)        

### RHESSys-Multiscale (RHESSys-MSR)    
* New aspatial approach is superimposed on the original spatially explicit routing within RHESSys    
* Allows the model to better account for forest density reduction, species interactions, and urban eco-hydrology    
* Allows for finer scale lateral water and nutrient transport often driven by land cover heterogeneity rather than topographic gradients (i.e., redistribution of water between open space and vegetated patches, or between roofs and lawns in the urban context).   

### How It Works    
Multiscale routing (MSR) allows for interactions (notably the routing of water and shading between) among model units (a **_patch family_** unit containing multiple **_patches_**) and their associated vegetation types that are typically at scales too small (<30m) to characterize explicitly. Hypothetically, this allows for the (within patch family) transfer of water between neighboring patches of thinned and unthinned trees, or from a sidewalk to a lawn – none of which would typically be represented/accounted for when modeling at a 30m grid (patch) cell.     
Example: ONE patch family, containing THREE patches: patch1 (tree & grass), patch2 (shrub & grass), and patch3 (grass only)    

![PatchFamilyConcept](https://github.com/RHESSys/RHESSys/assets/3721146/6c4c5fcc-928c-4d08-92e7-74f735c7322a)

![PatchFamilyDetail](https://github.com/RHESSys/RHESSys/assets/3721146/c0924e91-a6ad-495c-8f99-a2a62842adb2)

### How to use    
 [Instructions for use](https://github.com/RHESSys/RHESSys/wiki/MSR-application)    
Or see “MultiscaleRoutingSetup.docx” in the main RHESSys repository at /util/Multiscale

### Characterization in RHESSys
RHESSys uses patches as the smallest spatial unit. Multiscale routing leverages the existing spatial units in RHESSys by placing multiple patches in the exact same location.  These co-located patches together are a patch family, and the routing of multiscale routing, termed “local routing” occurs between these patches, in addition to the normal topographic hillslope routing present in RHESSys which functions as normal.    

* Patches reflect distributions of land cover (species, open-space gaps)    
* Assumes that these land covers are well mixed  within a patch family     
* Exchanges based on rules (e.g., root accessibility) and moisture gradients    
* Multiple aspatial patches within a family allow for within patch heterogeneity    
* Aspatial patches can differ by:    
    * vegetation type (biomass, height, root depth)    
    * Surface coverage (open areas, thinned areas, remaining trees)    
    * surface properties (litter)    
* Exchanges of water between trees, between trees and open space (root-based access to neighboring tree stores)    

### Multiscale Routing Logic in RHESSys
Multiscale routing can hypothetically simulate any number of water transferring processes that occur at scales smaller than RHESSys models topographically.  The first demonstration though will simulate the access/lack of access that trees and other vegetation have due to their roots. New uses of multiscale routing will require rethinking the logic behind how water is routed within a patch family.

### Multiscale Routing in RHESSys – Root Access
The terms, equations, and graphics here describe how we simulate the transferring of water between neighboring vegetation due to root access (or lack thereof). 

### Terms

|Variable|Representation|
|--------|--------------|
For patch X (A, B, C, etc.)| _p    
Storage| stor    
Change in storage| Δ    
Root zone| RZ    
Unsaturated zone| UN    
Saturated zone store| SA    
Field capacity| FC    
Sharing coefficient (losing)| sh_l    
Sharing coefficient (gaining)| sh_g    
Max stomatal closure| max_sc    
Wilting point| WP    
Conductivity| k    
Proportion of RZ+UN depth that’s root zone| z_pct_pRZ      
Proportion of RZ+UN depth that’s unsaturated zone| z_pct_pUN    
Overall (RZ & UN) change in water for patch p: Δ_p| patch family mean(RZ stor + UN stor) - (RZ stor p + UN stor p)    

General outline: Water moves between patches, with each patch moving towards the patch family average, mediated by the sharing coefficient.    

![PatchFamilyEquations](https://github.com/RHESSys/RHESSys/assets/3721146/3f426a8e-6cd9-44e4-9dfd-1c7684a5465f)

![PatchFamilyRoots](https://github.com/RHESSys/RHESSys/assets/3721146/e4389a39-85e9-4981-aaaf-929eadcaf8ec)

#### Internal Loop Mechanics (RZ & UNSAT)    
1)	Mean wetness (depth water) is found by summing root zone + unsat zone * patch area, and dividing by the number of patches (not including patches with both sharing coefficients = 0)    
2)	For patches < mean wetness, find the delta (difference from mean) for each patch, accounting for losing sharing coefficient, and also sum both the actual and potential loss volumes (sum of deltas including and not including sharing coef)    
E.g. delta_loss = (rz_stor + unsat_stor) * patch_area * loss_sharing_coef    
3)	For patches > mean wetness, find delta for each patch, accounting for both the gaining sharing coefficient, and the amount of water made available when losing (via sum_actual_losses/sum_potential_losses)    
4)	For patches < mean, adjust amount lost, for cases where less than the allocated loss was taken by gaining patches (eg if gaining coeff is >1)    

### Multiscale Routing in RHESSys – Shading    
Shading can occur when the vegetation of other patches within a patch family creates a higher angle to the horizon than the horizon angle map input to RHESSys. Equations below show derivation of angle. Adjustment of kdown (direct and difuse) occurs:     
1)	IF (patch family angle - base horizon angle) > 1hr of base horizon angle based on current day length (e.g. if day is 12 hrs and horizon covers 180 degrees, 1hr is 15 degrees)    
2)	Adjust      

![PatchFamilyShading](https://github.com/RHESSys/RHESSys/assets/3721146/82d90292-ca1f-491b-ba1f-3e85a0dfc270)

  

### Multiscale Routing in RHESSys – Thinning and Fire
**Thinning works**    
-	Area can’t change    
-	Dealing with percent cover
    -	New shaded parameters
    -	VPD variable with shade?
-	Understory removal happens everywhere
-	Selection thinning on specific aspatial patches

**Fire Spread**
-	Slope and wind are the same across patch family
-	Litter load and 1-AET/PET calculated at patch level, turned into probabilities, spatially averaged across patch family


**Fire Effects**
-	Done per patch




