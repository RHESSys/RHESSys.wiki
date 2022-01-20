## Modeling with an overstory and understory    
### Problem: understory not growing    
Vegetation **other than grass or herbs** may not show productive growth when included as an understory, i.e. tree overstory with a shrub understory. Check ecological references, consult experts about the area, or actually visit the site to observe if the 'understory' vegetation is actually growing **_under_** the tree - or if it exists mostly in the gappy areas between the trees.    

_Strategies to try:_    
* If including an understory directly beneath the overstory, reduce the worldfile state variable values for cover fraction/gap fraction of the overstory vegetation (to allow light to reach the understory vegetation, i.e. if overstory cover fraction is 1 (100%), then the understory will be almost completely shaded).    
* Set model up with a Multi-scale routing aspatial patch structure (_patch families_), giving each vegetation a percent coverage of the patch rather than setting up an understory directly under an overstory - so vegetation of different heights are contained within the patch, but an overstory vegetation doesn't inhibit an understory vegetation's productivity. MSR allows hydrologic and fire interactions between patches in the family, but will allow each patch in the family (i.e. each vegetation type) to be effected by evaporative, shading, radiation exposure processes separately.      
    [About MSR](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing-(MSR))    
    [Set up and application of MSR](https://github.com/RHESSys/RHESSys/wiki/MSR-application)    
    Note - MSR still allows an understory to be placed under an overstory, as well as allow different vegetation types to coexist in the patch family. For example, Tree overstory with a direct grass understory in one patch of the family, coexisting with shrubs in a second patch of the family.


