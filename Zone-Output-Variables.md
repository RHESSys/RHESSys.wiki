# Zone OUTPUT FILTER variables    
(for output filter _level_ name zone)    

[Back to Filter Information](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    

These are output variables available with an _OUTPUT FILTER_: when **-of OutputFilterFileName.yml** is used on the command line.    
Limited predetermined (historical) _STANDARD_ output variables are generated when the -z command line option is used - in lieu of the -of command line option.    
Only one command line output option can be used in a RHESSys run - either historical Standard output (-b, -h, -z, -p, -c) OR Output Filter output (-of).    

## Meterological variables    

  

Variable Name|Units|Description
|--------------------|---------------------------|-----------------|
x| meters  |
y |   meters  |
z |   meters  |
x_utm|meters   |
y_utm|meters   |
z_utm|meters   |
rain_interpolate|| rain after interpolation
tmax_interpolate|| tmax after interpolation
tmin_interpolate ||tmin after interpolation
area| m2|
aspect|    degrees|
atm_trans| 0 - 1  |
base_station_effective_lai|    m^2 / m^2|
cloud | 0 - 1  |
cloud_fraction| 0 - 1|
cloud_opacity | 0 - 1|
CO2| ppm |
cos_aspect| DIM |
cos_slope| DIM |
rain_duration| hours/day  |
Delta_T | C degrees|
e_dewpoint| Pa|
e_horizon | cos of angle to normal of flat|
e_horizon_topog | cos of angle to normal of flat|
effective_lai| area wt. average m^2/m^2|
lai||
total_stemc||
height||
Kdown_diffuse | Kj/(m^2*day) |
Kdown_diffuse_calc |Kj/(m^2*day) |
Kdown_diffuse_adjustment  |0-1 |
Kdown_diffuse_flat  |Kj/(m^2*day) |
Kdown_diffuse_flat_calc |Kj/(m^2*day) |
Kdown_direct   |Kj/(m^2*day) |
Kdown_direct_calc Kj/(m^2*day) |
Kdown_direct_adjustment   |0-1 |
Kdown_direct_flat  | Kj/(m^2*day)|
Kdown_direct_flat_calc |  Kj/(m^2*day) |
LAI_temp_adjustment |0 - 1  |
LAI_scalar |DIM|
Ldown |W/m2 |
Ldown_night  | W/m2 |
Ldown_day  | W/m2  |
ndep_NO3  |kg/m2/day |
ndep_NH4  |kg/m2/day   |
PAR_direct |umol(m^2*day) |
PAR_diffuse    |umol(m^2*day) |
precip_lapse_rate   |m water /m/m |
radrat   | ratio |
rain |m water |
rain_hourly_total  | m water |
relative_humidity   | 0 - 1  |
sin_aspect |DIM|
sin_slope |DIM|
slope| degrees |
snow |m water |
snow_hourly_total||
surface_Tday   |deg C |
surface_Tnight |deg C |
tdewpoint |degrees C |
vpd_max   |Pa |
w_horizon  |cos of angle to normal of flat |
w_horizon_topog  |cos of angle to normal of flat |
wind |m/s|
wind_direction  |  degrees |    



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