Defines linkages between spatial units    
Denotes upslope and downslope neighbours for each patch    
Supports multiple flowpath routing    
Includes partitioning of flow to downslope neighbours    
Differentiates between patches which contain streams and upslope patches    
Defines flow network topology    
Created from GRASS rasters using a program called cf10.0b3    
Not required if TOPMODEL is used as lateral soil moisture redistribution option (I.e. no –r on the command line)

|Patch ID | Zone ID| Hill ID| Centroid -X| Centroid| -Y Centroid| -Z Accumulated-Area*| Area*| Land type| Total Gamma| Number of Adjacent Patches|    
|-------|-------|-------|--------|--------|--------|--------|--------|--------|---------|   

Then for each adjacent patch
Patch ID	Zone ID	Hill ID	Local Gamma
And for road patches only - print ID of closest downslope stream patch
Patch ID	Zone ID	Hill ID	Road Width