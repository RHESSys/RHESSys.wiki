### Met Station Based Climate Data - Standard method of climate data input

Climate data in this form is based on having a single file for each meteorological station available. Each base station is represented by it's own base station file, and separate files for each climate variable as listed in the base station file. At the very least, daily time series of tmin, tmax, and rain are required.

Climate inputs are linked to particular zones by the climate station ID affiliated with that zone. A single climate station (or base station) will typically serve multiple zones within the landscape. Each base station is described by a base station file.

**Example Base Station File:**

|Input|Description|
|---------|---------|    
101| base_station_id    
100.0| x_coordinate    
100.0| y_coordinate    
22.9| z_coordinate    
2.0| effective_lai    
22.9| screen_height    
clim\rbw_prime_annual| annual_climate_prefix    
0 |number_non_critical_annual_sequences    
clim\rbw_prime_monthly| monthly_climate_prefix    
0 |number_non_critical_monthly_sequences    
clim\rbw |daily_climate_prefix    
2   |number of optional inputs| 
ndep_NO3 |extension of optional input|   
ndep_NH4   |extension of optional input| 
0  |number_non_critical_hourly_sequences  
clim\rbw_prime_hourly| hourly_climate_prefix    
0| number_non_critical_hourly_sequences    

## Climate Input

|File Extension | Description | Units    
|----------------|-------------|---------|    
.rain (REQUIRED)| precipitation (rain + snow) | meters     
.tmin (REQUIRED)| minimum daily temperature | °C    
.tmax (REQUIRED)| maximum daily temperature | °C    
.tavg | average daily temperature | °C    
.dayl | day length | seconds    
.daytime_rain_duration | duration of rainfall | hours    
.LAI_scalar | zone and seasonal scaling of LAI; only applied to stratum of non-zero height | Unitless    
.Ldown | incoming longwave radiation | KJ (meters2/day)    
.Kdown_direct | incoming direct shortwave radiation | KJ (meters2/day)    
.Kdown_diffuse | incoming diffuse shortwave radiation | KJ (meters2/day)    
.ndep_NO3 | nitrogen deposition as NO3 | kg (meters2/day)    
.ndep_NH4 | nitrogen deposition as NH4 | kg (meters2/day)    
.PAR_direct | incoming direct PAR radiation | KJ (meters2/day)    
.PAR_diffuse |	incoming diffuse PAR radiation | KJ (meters2/day)    
.relative_humidity | Relative Humidity | Range (0-1)    
.tday | Mean Daytime Temperature | °C    
.tnightmax | Night time temperature at sundown (used for soil heat flux) | °C    
.tsoil | Soil temperature | °C    
.vpd | Vapour pressure deficit | Pa    
.wind | Wind speed | meters/sec    
.CO2 | Carbon Dioxide | parts per million/year    
.lapse_rate_tmin | minimum daily temperature lapse rate with elevation | °C/m    
.lapse_rate_tmax | maximum daily temperature lapse rate with elevation | °C/m

All possible base station filenames must be listed in the worldfile header, as described in the discussion of grass2world below.


### **Format for Time Series Input Files**

The first line of each input time series file must give the start date of the time series. Following the start date, time series values are listed sequentially (beginning date of data followed by one value for each day, so the first value will represent the precip for the first day, followed by each consecutive day). For example: example_simulation_daily.rain will contain the following: 

1986 1 1 1    
0.0028    
0.000    
0.0157    
0.000 