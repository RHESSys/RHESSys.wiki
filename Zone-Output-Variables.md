# Zone OUTPUT FILTER variables    
(for output filter _level_ name zone)    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    

These are output variables available with an _OUTPUT FILTER_: when **-of OutputFilterFileName.yml** is used on the command line.    
Limited predetermined (historical) _STANDARD_ output variables are generated when the -z command line option is used - in lieu of the -of command line option.    
Only one command line output option can be used in a RHESSys run - either historical Standard output (-b, -h, -z, -p, -c) OR Output Filter output (-of).    

## Meterological variables    

  

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
x|meters|
y|meters|
z|meters|
x|x_utm|
cloud|0-1|
rain_duration|hours per day|
rain|meters of water|
snow|meters of water|
relative_humidity|0-1|
vpd_max|Pa|
wind|meters/second|wind speed
wind_direction|degrees|    




These variables must all be preceeded with the prefix metv (i.e. metv.prcp)  

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
metv.abshd|           (kg/m3)| absolute humidity deficit 
metv.dayl|            (s)|     daylength 
metv.dayl_ravg|       (s)| 21 day running average of daylength 
metv.pa|              (Pa)|    atmospheric pressure 
metv.ppfd|            (umol/m2/s)| PAR photon flux density 
metv.prcp|            (m)| precipitation                     
metv.rootup_temp|        |   temperature multiplier for root N uptake 
metv.swavgfd|         (W/m2)|  daylight average shortwave flux 
metv.swabs|           (W/m2)|  canopy absorbed shortwave flux 
metv.swtrans|         (W/m2)|  transmitted shortwave flux 
metv.temp_mult|       (DIM)| runningsavg temperature for decomp (NEW) 
metv.tmax|            (deg C)| daily maximum air temperature 
metv.tmin|            (deg C)| daily minimum air temperature 
metv.tmin_ravg|       (def C)| 21 day running avg of daily min air temperature 
metv.tavg|            (deg C)| daily average air temperature 
metv.tday|            (deg C)| daylight average air temperature 
metv.tnight|          (deg C)| nightime average air temperature 
metv.tnightmax|       (deg C)| nighttime maximum air temperature 
metv.tsoil|           (deg C)| daily soil temperature, avg, top 10 cm 
metv.tsoil_avg|       |        avg soil temp over the branching period 
metv.tsoil_sum|       (deg C)| daily summation of soil temp     (NEW) 
metv.tnight_max|      (deg C)| nighttime max average air temperature 
metv.vpd|             (Pa)|    vapor pressure deficit 
metv.vpd_ravg|        (Pa)| 21 day running average of vpd 
metv.vpd_day|	(Pa)|    vapor pressure deficit during day time hours 
metv.vpd_night|	(Pa)|    vapor pressure deficit during night time hours