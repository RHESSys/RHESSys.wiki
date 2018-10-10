If you have areas in your watershed that are either rock or water, then you need to use map(s) that spatially designate those areas. You would need:
1) a vegetation map that identifies areas that ARE vegetated and areas that are NOT vegetated (each type with it's own ID)        
2) a soil map that identifies areas that are soil, and areas that are water or that are rock (each type with it's own ID.    
    (you may have all 3: soil, water, and rock)

(However, if it is only a small part of the watershed, i.e. < 0.1%, it may be fine to ignore it as a separate class - and just classify it as a soil or veg type similar to the soil or veg in the surrounding area, as such a small water body or area of rock may have little to no effect overall)

### Vegetation
For the vegetation definition files - use the same Non-Veg def file for areas that are either water or rock, essentially
you just want to tell RHESSys that there is NO vegetation in a given area (i.e. veg_nonveg.def). 

### Soil
For soil definition files - use separate definition files for areas that are either water or rock (i.e. soil_water.def, soil_rock.def).    
For rock areas - set hydraulic conductivity (Ksat_0 in soil def file) very low (i.e. 0.0001, but not 0).     
For water areas - it depends on the type of water body it is, i.e. a lake or reservoir. Then set a value for a detention store in the soil def file (i.e. 3.0 detention_store_size).    


