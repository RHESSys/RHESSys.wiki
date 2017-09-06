# Output and Run-time options    
TOGETHER, the TEC file and options on the RHESSys command line determine what results are written to the output files (temporally and spatially).       
TEC file – determines the TIMING of output    
RHESSys command line options – determine the SPATIAL scale of output     
   	    -b = basin output    
	    -g = growth output    
	    -h = hillslope output    
	    -z = zone output    
	    -p = patch output    
	    -c = stratum output 

Output files for each of the four TEMPORAL levels will **always** be built and written to the output directory.    
Temporal output file extensions:        
.hourly    
.daily    
.monthly    
.yearly    

However, result data will not be written to a temporal output file unless it is specified in the TEC file. For example, if only print_daily_on is included in the TEC file, only the .daily file will have results written to it, and the .hourly, .monthly, and .yearly files will be empty.

Additionally, SPATIAL level output files will only be constructed when the corresponding command line option is included on the RHESSys command line (basin, hill, zone, patch, stratum, and growth output is also available for a number of the spatial/temporal combinations). If only the -b command line option is included on the command line, then only the basin output files will be built.

**Example:**    
TEC events print_daily_on & print_daily_growth_on are included in the tecfile.    
Options -b & -g are included on the RHESSys command line.   
 
Output files constructed | Data written
|-------------------------|--------------|    
Prefix_basin.hourly|empty 
Prefix_basin.daily|Results
Prefix_basin.monthly|empty
Prefix_basin.yearly|empty
Prefix_grow_basin.hourly|empty
Prefix_grow_basin.daily|Results
Prefix_grow_basin.monthly|empty
Prefix_grow_basin.yearly|empty   

(Output files for each definition file used as input are also constructed.)

To see what variables are associated with each spatial/temporal output file:    
http://fiesta.bren.ucsb.edu/~rhessys/appendices/appendix_c_output/appendixc.html    

Maintenance is suggested on a regular basis to eliminate empty files (the output directory can get very crowded!)

Suggestion for organizing output automatically    
In the RHESSys command line script file, include commands to automatically delete empty files (ie. if only daily output is being written to the out directory, include the following commands:    

    rm ../out/*hourly    
    rm ../out/*monthly    
    rm ../out/*yearly    

Output files are constructed for each definition parameter file used as input. So if you have one basin def file, one hillslope def file, one zone def file, two landuse def files, three different soil def files and seven different vegetation def files as input - then fifteen different output parameter files will be constructed. Each of these will output parameter values that were used in the simulation, which is wonderful for documentation/records - but can over populate the output directory.    
One way to manage these files is to include commands in the RHESSys command line script file that automatically write all of this data to just one file rather than fifteen separate files.    
To write all parameter data to one file, include the following commands:    

    pr -F ../out/output_prefix*params > ../out/output_prefix.ParsUsed    
    rm ../out/output_prefix*params        
    (where output_prefix is the prefix name you assigned to the output with the -pre command line option)


## Basin Hourly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------| 
hour 
day 
month 
year 
basinID 
pot_surface_infil 
sat_def_z 
sat_def 
rz_stor 
unsat_stor 
rz_drainage 
unsat_drainage 
subsur2stream_flow 
sur2stream_flow 
streamflow 
gw.Qout 
gw.storage 
detention_store 
%sat_area 
litter_store 
canopy_store 
precip 
routedstreamflow

## Basin Hourly Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------| 
hour 
day 
month 
year 
basinID 
gwNO3 
gwNH4 
gwDON 
gwDOC 
streamflow_NO3 
streamflow_NH4 
streamflow_DON 
streamflow_DOC 
gwNO3out 
gwNH4out 
gwDONout 
gwDOCout 
StreamNO3_from_surface 
StreamNO3_from_sub


## Basin Daily Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|    
day 
month 
year 
basinID 
pot_surface_infil 
snow_thr
sat_def_z 
sat_def 
rz_storage 
unsat_stor 
rz_drainage 
unsat_drain 
cap 
evap 
snowpack 
trans 
baseflow 
return 
streamflow 
psn 
lai 
gw.Qout 
gw.storage 
detention_store 
%sat_area 
litter_store 
canopy_store 
%snow_cover 
snow_subl 
trans_var 
acc_trans 
acctransv_var 
pet 
dC13 
precip 
pcp_assim 
mortf 
tmax 
tmin 
tavg 
vpd 
snowfall 
recharge 
gpsn 
resp 
gs 
rootdepth 
plantc 
snowmelt 
canopysubl 
routedstreamflow 
canopy_snow 
height 
evap_can 
evap_lit 
evap_soil 
litrc 
Kdown 
Ldown 
Kup 
Lup 
Kstar_can 
Kstar_soil 
Kstar_snow 
Lstar_can 
Lstar_soil 
Lstar_snow 
LE_canopy 
LE_soil 
LE_snow 
Lstar_strat 
canopydrip 
ga


## Basin Daily Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------| 
day 
month 
year 
basinID 
lai 
gpsn 
plant_resp 
soil_resp 
nitrate 
sminn 
surfaceN 
plantc 
plantn 
cpool 
npool 
litrc 
litrn 
soilc 
soiln 
gwNO3 
gwNH4 
gwDON 
gwDOC 
streamflow_NO3 
streamflow_NH4 
streamflow_DON 
streamflow_DOC 
gwNO3out 
gwNH4out 
gwDONout 
gwDOCout 
denitrif 
nitrif 
DOC 
DON 
root_depth 
nfix 
nuptake 
grazingC 
StreamNO3_from_surface 
StreamNO3_from_sub 
N_dep 
fertilizer_store   


## Basin Monthly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------| 
month 
year 
basinID 
streamflow 
streamflow_NO3 
denitrif 
DOC 
DON 
et 
psn 
lai 
nitrif 
mineralized 
uptake


## Basin Yearly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year 
basinID 
streamflow 
streamflow_NO3 
denitrif 
DOC 
DON 
et 
psn 
lai 
nitrif 
mineralized 
uptake 
num_thresh 
pet

## Basin Yearly Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year 
basinID 
gpsn 
plantresp 
newC 
soilhr 
strN 
denitrif 
root_depth 
mortf

## Hillslope Daily Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID rain_thr snow_thr sat_def_z sat_def unsat_stor unsat_drain cap evap snow trans baseflow return streamflow psn lai gw.Qout gw.storage area

## Hillslope Daily Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID lai gpsn plant_resp soil_resp nitrate sminn surfaceN plantc plantn cpool npool litrc litrn soilc soiln gwNO3 gwNH4 gwDON gwDOC streamflow_NO3 streamflow_NH4 streamflow_DON streamflow_DOC gwNO3out gwNH4out gwDONout gwDOCout denitrif nitrif DOC DON root_depth nfix nuptake grazingC StreamNO3_from_surface StreamNO3_from_sub

## Hillslope Monthly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
month year basinID hillslopeID streamflow streamflow_NO3 snowpack denitrif DOC DON et psn lai nitrif mineralized uptake area

## Hillslope Yearly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year basinID hillslopeID streamflow streamflow_NO3 denitrif DOC DON et psn lai nitrif mineralized uptake area

## Zone Hourly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year hour basinID hillID ID rain snow tday tavg vpd Kdown_direct Kdown_diffuse PAR_direct PAR_diffuse


## Zone Daily Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID ID rain snow tmax tmin vpd Kdown_direct Kdown_diffuse PAR_direct PAR_diffuse Ldown relH aspect z slope ehr whr tdew edew transmis wind deltaT clearskytransmis tcoeff1 cloudfrac

## Zone Daily Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID ID rain snow tday tavg vpd Kdown_direct Kdown_diffuse PAR_direct PAR_diffuse

## Zone Monthly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
month year basinID hillID zoneID precip K_direct K_diffuse tmax tmin


## Patch Daily Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID zoneID patchID rain_thr detention_store sat_def_z sat_def rz_storage potential_rz_store rz_field_capacity rz_wilting_point unsat_stor rz_drainage unsat_drain sublimation return evap evap_surface soil_evap snow snow_melt trans_sat trans_unsat Qin Qout psn root_zone.S root.depth litter.rain_stor litter.S area pet lai baseflow streamflow pcp recharge Kdowndirpch Kdowndiffpch Kupdirpch Kupdifpch Luppch Kdowndirsubcan Kdowndifsubcan Ldownsubcan Kstarcan Kstardirsno Kstardiffsno Lstarcanopy Lstarsnow Lstarsoil wind windsnow windzone ga gasnow trans_reduc_perc pch_field_cap overland_flow height ustar snow_albedo Kstarsoil Kdowndirsurf Kdowndifsurf exfil_unsat snow_Rnet snow_QLE snow_QH snow_Qrain snow_Qmelt LEcanopy SED snow_age

## Patch Daily Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID zoneID patchID lai plantc plantn net_psn plant_resp soil_resp litr1c litr2c litr3c litr4c litr1n litr2n litr3n litr4n lit.rain_cap soil1c soil2c soil3c soil4c soil1n soil2n soil3n soil4n soilDON soilDOC denitrif netleach DON_loss DOC_loss soilNO3 soilNH4 streamNO3 streamNH4 streamDON streamDOC surfaceNO3 surfaceNH4 surfaceDOC surfaceDON height nuptake root_depth nfix grazingC area

## Patch Monthly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
month year basinID hillID zoneID patchID leach denitrif soil_moist_deficit et psn DOC DON lai nitrif mineralized uptake theta snow area nitrate sminn


## Patch Yearly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year basinID hillID zoneID patchID num_threshold_sat_def peaksweday meltday leach denitrif DOC_loss DON_loss psn trans et lai nitrif mineralized uptake Theta sd pkswe pktrans pkpet streamflow Qin Qout rec.wyd rec.pet.wyd ndays_sat ndays_sat70 midsm_wyd area pet pcp burn snowin pot_recharge recharge recharge.wyd pot_recharge.wyd

## Patch Yearly Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year basinID hillID zoneID patchID litter_c soil_c litter_n soil_n nitrate sminn root_depth

## Stratum Daily Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID zoneID patchID stratumID lai evap APAR_direct APAR_diffuse sublim trans ga gsurf gs psi leaf_day_mr psn_to_cpool rain_stored snow_stored rootzone.S m_APAR m_tavg m_LWP m_CO2 m_tmin m_vpd dC13 Kstar_dir Kstar_dif Lstar surf_heat height covfrac vegID

## Stratum Daily Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
day month year basinID hillID zoneID patchID stratumID proj_lai leafc leafn cpool npool dead_leafc frootc frootn live_stemc live_stemn leafc_store leafn_store dead_stemc dead_stemn live_crootc live_crootn dead_crootc dead_crootn cwdc mresp gresp psn_to_cpool age root_depth gwseasonday lfseasonday gsi nlimit fleaf froot fwood Nuptake smin2pl retrans2pl mort_fract


## Stratum Monthly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
month year basinID hillID zoneID patchID stratumID lai psn lwp

## Stratum Yearly Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year basinID hillID zoneID patchID stratumID psn lwp root_depth

## Stratum Yearly Growth Output 
   
RHESSys Output Abbreviation|Description|Units     
|--------------|----------------|-------------|
year basinID hillID zoneID patchID stratumID proj_lai leafc leafn frootc frootn stemc stemn cwdc cwdn psn cpool mortfract