[About](#introduction)    
[Spin up the Model](#model-spin-up)    
[Calibration](#model-calibration)
[Basic Run](#basic-run)


[Initializing vegetation with target driven spinup](https://github.com/RHESSys/RHESSys/wiki/Initializing-vegetation-with-target-driven-spinup)

### Introduction

A number of models are embedded in RHESSys that use mathematical representations of the key controls on ecosystem processes. While these relatively simple models are unable to capture every process in a forested ecosystem, they can help explain key mechanisms and responses. RHESSys uses many parameters to describe typical soil, vegetation, and land use characteristics. These parameters, stored in the default files, have values that stay constant through a model run. Literature based estimates have been used to compile values for common vegetation and soil types. If your site requires a vegetation or soil type for which a default file has not been developed, you will need to develop your own default files by researching the relevant literature (see special module Developing soil and vegetation parameters).    

In an ideal process based model, all parameters would represent directly measurable quantities. While efforts have been made in the development of RHESSys to limit the number of calibrated parameters, several hydrologic parameters commonly require calibration. These parameters reflect drainage efficiency and storage capacity of soils. While soil depth and hydraulic conductivity can be measured for a block of soil, the effective value of these parameters at spatial scales typically used in a model cannot be directly measured. Further, values for these parameters integrate the impact of soil heterogeneity and include impacts of macro pore and preferential flowpath distributions. Calibration of these parameters is usually based on measures of fit between observed and modeled hydrographs. Consequently, although initial values for these parameters vary spatially, calibration applies a watershed-wide scaling factor.    

The four independent parameters that are typically calibrated in RHESSys are the decay of hydraulic conductivity with depth (m), saturated soil hydraulic conductivity at the surface – Ksat0 (K), and two groundwater parameters which control the proportion of infiltrated water that bypasses soil (via macropores and fractures) to a deeper groundwater table (gw1), and the rate of lateral flow from a hillslope scale groundwater table (modeled as a linear reservoir) to the stream channel (gw2). This module will take you through the process of calibration to establish a set of parameters to use in a basic RHESSys simulation. However, prior to calibrating or running model simulations for predictive purposes, values for the state variables in the worldfile must be initialized.

## Model spin-up    
One way to initialize the model is to 'spin it up'. This is a preliminary RHESSys simulation you will run to establish values for the state variables in the worldfile. The 'spin-up' period in RHESSys is the time of adjustment it takes for the model to reach a state of equilibrium in vegetation and soil carbon (C) and nitrogen (N) stores. The period of time required for the model to reach equilibrium will vary depending on the characteristics of the landscape you are spinning up (i.e. type of climate, vegetation and soil). A spin-up period of several hundred years is often necessary, due to the slow development of soil organic matter pools, which may have turnover times on the order of decades. Vegetation is an important spatial and temporal dynamic component in the vegetation-soil-water relationship. Therefore, when spinning-up a worldfile, the model should be run as a dynamic system to allow vegetation to adapt, evolve and respond to the seasonal and interannual cycles of climate, water redistribution in the system, and soil organic matter pools. RHESSys has the ability to output the current value of all state variables at any particular point of a simulation, thus, generating a new worldfile. For example, at the end of a 100-year spin-up simulation, a new worldfile can be output, reflecting estimates of C and N values (as well as all other state variables) attained after 100 years of processing. The resultant worldfile produced by the spin-up process can then be used as the input worldfile (starting point) for subsequent RHESSys simulations. By using the 'output_current_state' option in the TEC file a new worldfile can be output at the end of the spin-up period.    

### Spin-up strategies    
   
To obtain a reasonable hydrologic parameter set (m, K, gw1, gw2) to employ in the spin-up period, it may be advantageous to test a range of possible parameter sets (see calibration procedure) with the vegetation in static mode (see special module Hydrologic modeling with prescribed vegetation), where the vegetation does not change and soil decomposition does not occur. Running the model in static mode allows you to focus on the hydrologic component of the system without the dynamic influence that vegetation has on the system. As this parameter set would only reasonably model the hydrologic component of the system, it is therefore a temporary parameter set to be employed only in the spin-up period. The spin-up itself must be run in dynamic mode to simulate carbon and nitrogen cycling processes more fully. Initial calibration in static mode is simply designed to give you a reasonable starting point for the hydrologic parameters used in the spin-up simulation. In the event you do not have vegetation estimates (LAI) to initialize and run the model in static mode, the following standard set of hydrologic parameters can be used for the spin-up period: m=1, K=10, gw1=0, gw2=0.    

[Initializing vegetation with target driven spin up](https://github.com/RHESSys/RHESSys/wiki/Initializing-vegetation-with-target-driven-spinup)

_Cold start_ - Soil, litter, and vegetation worldfile state variables are initialized in the template at very low or zero values and the model is run until a statistical equilibrium is achieved.   
 
_Warm start_ - Reduces model spin up time. Soil, litter, and vegetation worldfile state variables are initialized in the template from literature values or estimates from a previous simulation in a similar biogeographic region.
Depending on the spatial heterogeneity of your patch structure, or the size of your landscape, a spin-up period of several hundred years can take a substantial amount of processing time. Therefore, it might be easier to do a model spin-up using a single hillslope or patch dataset isolated from your watershed. Once this spin-up is complete, use the resulting worldfile state variable values to initialize vegetation, litter, and soil state variables in the template, and then generate a new worldfile for the full landscape.    

RHESSys requires climate data to run a simulation, however, you will generally find that most climate data records don't extend beyond 50 years or so. Since spinning-up a worldfile can often take several hundred years, you would need a much longer climate data set. One way to approach this is to run a spin-up simulation for the length of time for which you have climate data, output a new worldfile with the 'output_current_state' TEC event, and then restart the spin-up simulation with the new worldfile. You would repeat this process until soil N and C stores had stabilized (i.e. do not show any long term upward or downward trends). Another approach would be to create extended climate files by repeating the climate data.

_Spin-up process_    
The following exercise is intended to acquaint you with the process of spinning-up a worldfile. You will use the RHESSys User Interface to run a 1-year spin-up simulation (using the worldfile and flowtable you created in Module II), outputting a new "spun-up" worldfile and result files.    
Due to the time involved to spin-up the worldfile to equilibrium for the site used in these exercises, a spun-up worldfile has been provided for you (world.w8) to use in later simulations. This worldfile has been spun-up for 450+ years and reflects RHESSys estimates for an old-growth homogenous conifer forest.  
  
_Spin-up tecfile_    
In your tecfiles directory, create a TEC file that includes the 'output_current_state' event that will tell RHESSys to output the conditions for all state variables at a given time.    
At the Unix prompt type the following command to start vi (or use another text editor):    
unix> vi tec.spinup (insert the following text (i) and write it to the new file :wq)    

1978 1 1 1 print_daily_on    
1978 1 1 2 print_daily_growth_on    
1978 12 31 24 output_current_state    

_To run the script manually:_    

    U> nice nohup ./script_file_name &    

(nice = Invokes a command with an altered scheduling priority. This option should be used when running simulations on multi-processor machines that are shared by multiple users.    
nohup = Runs a command even if the session is disconnected or the user logs out.    
./ = Reads the file in the directory you are in and runs commands from the script_file_name The & runs the job in the background and returns the prompt straight away, allowing you do run other programs while waiting for that one to finish.)    
You will not receive a message when a process is finished, however, you can check on the status of any processes you have running with the U> ps –u | grep userID command. The ps command will also tell you the process ID (PID). In the event you want to cancel a job, use the U> kill PID command.

_Spin-up simulation results - maintenance_    
Move to the worldfiles directory. Because you gave RHESSys the TEC event 'output_current_state', a new worldfile will have been generated in the worldfiles directory after the simulation completes the day specified in the TEC file. It will have the name of the original worldfile you used in the simulation followed by the date the new worldifle was generated and the extension .state - i.e. world.tutorial.Y1958M12D31H24.state. Because of the long, cumbersome name given to the new worldfile, you will probably want to rename it (U> mv command). Either overwrite the original non-spun-up worldfile (world.tutorial) by giving the new worldfile that same name, or add an extension to this new worldfile to reflect the number of years the worldfile has been spun-up (i.e. world.tutorial.su1) and retain the original. Keep in mind that a worldfile can be a very large file requiring considerable disc space; therefore, multiple worldfiles may cause disk space issues.

Move to the out directory. In the TEC file, you requested daily and daily_growth output, and in the interface, you requested the command line options for basin and growth output. In combination, these two options produced basin.daily and grow_basin.daily ascii output files in the out directory. Every simulation will construct an output file for each temporal level of output that RHESSys can aggregate result for: hourly, daily, monthly, and yearly. However, you only requested that daily and daily_growth output be written for this simulation, so only the daily and daily_growth output files would contain results. After running many simulations, the out directory can really fill up. It may be useful to delete useless files, and once you have results from many simulations, you may want to organize these in sub-directories within the out directory.

You may want to clean up the out directory by deleting the empty hourly, monthly, and yearly files with the Unix command:    
unix> rm *hourly (etc. for monthly and yearly)    
The * is a wildcard for any number of characters, allowing you to perform a command on any file ending in hourly. (Use the –f option with the remove command to avoid confirmation questions, i.e. U> rm -f *hourly) (Using the –l option with the UNIX ls command will tell you the size of all files in a directory, i.e. U> ls -l. This can be very useful for managing the out directory, as you can see what files contain data. This command will also show you file permissions, ownership, and the modification date)

_Determining model stabilization_    
To determine if the model has stabilized and the spin-up process is now complete, RHESSys output for plant and soil C and N from the spin-up simulation should be evaluated. Output for these variables is contained in the basin_daily_growth file. It is also useful to look at patterns for LAI, streamflow, and saturation deficit, which are contained in the basin_daily file. You will use the statistical and graphics program R to look at these results.

Move to the out directory (if you are not in the out directory, you will need to give R complete path names). In addition to the output files generated from the spin-up exercise, you should have three output files in this directory (w8.su75_grow_basin.daily, w8.su75_basin.daily, and w8.su225_grow_basin.daily) that you copied from the tutorial data in the Getting Started portion of the tutorial. As the output files generated in the spin-up exercise only reflect 1 year, output files from a 450-year spin-up have been provided for you for illustrative purposes.    
Start R simply by typing R at the Unix prompt. unix> R Some information on R will appear along with a standard > prompt.    
To determine if the model has stabilized, you are interested in looking at each of the following output variables from the grow_basin.daily files: plantc, plantn, soilc, soiln. First look at output after 75 years of processing, then after 225 years of processing in order to see how these variables have changed and moved toward stabilization.    
You may also want to look at streamflow, LAI, and soil moisture (computed by subtracting the variable unsat_stor from sat_def) from the w8.su75_basin.daily output file (for a complete list of the variables contained in each of the output files see the RHESSys website).

First you must read an ascii output file into R as a table, then plot each of the columns of interest using the following commands:    

    R> SuGrow75 = read.table("w8su75_grow_basin.daily", header=TRUE)
    R> SuGrow225 = read.table("w8su225_grow_basin.daily", header=TRUE)    

This will create two R tables called SuGrow75 and SuGrow225 that contain all of the output varialbles from the RHESSys files. You could look at a table simply by typing the table name at the R prompt, however, these files contain data for each day over multiple years for 19 different fields, so they are very long. Instead of looking at a long list of daily values, it may be more useful to simply see what type of output is contained in a file by listing the variable headings.    
To see the variable heading names for an output file, use the command R> names(SuGrow75)    
R only displays data for a certain width across the monitor, so the variable headings will continue to wrap to the end of the list. The numbers on the left side simply provide an index of the variable for the first entry displayed on a line.

Now plot a timeseries graph for one of the variables (plantc, plantn, soilc, soiln) from each of the tables to see how its trend has changed: 

    R> plot(SuGrow75$soiln)    
    R> plot(SuGrow225$soiln)

A new window should have opened and displayed a timeseries graph of soil nitrogen after 75 years, then after 225 years. You would use the same method to plot the other variables and examine the trends.    
The model may be considered stable when the plant and soil C and N variables are not trending up or down, not including small seasonal and annual fluctuations. The range of fluctuation should be relatively small, perhaps a magnitude on the order of 5% (take note of the y scale on the graph). If you have measurements or estimates for each of these variables, you should check model results against those values.    
You can plot the variable soiln from both the 75 year and 225 year spin-up’s on the same graph and see how soiln has changed over time with the additional years of processing. There are no spaces in the first command, type it as one continuous line (ylim sets the y axis, so soiln from both files is visible): R> 
plot(SuGrow75$soiln,ylim=c(min(SuGrow75$soiln), max(SuGrow225$soiln)),col="red") R> lines(SuGrow225$soiln,col="blue")

To quit an R session:    
R> q()

## Model Calibration    
Model calibration consists of modifying values of model input parameters in an attempt to match field conditions within some acceptable criteria. Observed streamflow data is available and easily obtained for many watersheds. Determining reasonable values for the calibrated parameters (m, K, gw1 and gw2 in this calibration) in RHESSys is done by measuring the correspondence of modeled streamflow to observed streamflow for goodness of fit. There may be many hydrologic parameter sets that acceptably reproduce observed ecosystem behavior. Equifinality refers to an observation that different initial conditions (combinations of parameter values) may generate similar, or equivalent, output from a model. The interactions between the components of such a complex system cannot be considered independently, and so different parameter combinations may arrive at the same end result. Testing a large number of parameter sets across a wide range of possible parameter space helps to reduce uncertainty. Methods (such as GLUE) exist to assess the behaviour of acceptable parameter sets, however, these will not be discussed here.

There are different methods of generating and sampling from the possible parameter space and calculating uncertainty. RHESSys generally employs the Monte Carlo method - a statistical sampling technique used to generate random parameter values from probability distributions, and the Nash-Sutcliffe efficiency metric - which measures the correspondence of modeled streamflow to observed streamflow for goodness of fit.

The RHESSys calibration interface helps to automate the procedure involved in running the model over randomly selected parameter values within a delimited range of parameters (using the Monte Carlo approach) and computing objective function values for each parameter set (using the Nash-Sutcliffe efficiency metric). It should be emphasized, however, that this is not a fully automated calibration procedure that results in optimized parameter sets. It is up to the user to view the results of the calibration, and choose desirable parameter set(s) based on values of objective function(s).

_Calibration strategies_    
Calibration Parameters: Calibration in RHESSys is usually focused on streamflow. However, if you have other observed data (i.e. daily nitrate, monthly psn, daily snowpack, etc...) it is possible to calibrate using these variables. It should be noted that m, K, gw1 and gw2 are hydrologic parameters; however, since water often exerts a strong control on biogeochemical cycling, there may be situations where calibration of these parameters using secondary variables (i.e. PSN) is appropriate. Standard RHESSys calibration involves varying m and K to achieve the ‘best’ correspondence between observed and modeled daily streamflow patterns - where best is usually defined as a high value of the Nash-Sutcliffe efficiency measure and a close match between observed and modeled total streamflow over the calibration period. Some users follow a more hierarchical calibration approach where first total annual streamflow volumes are matched and then further adjustments to m and K (within ranges that produce reasonable total streamflow volumes) are made.

A deeper groundwater model can also be included that utilizes the two additional parameters gw1 and gw2. If you choose to use this additional groundwater model, then gw1 and gw2 must also be calibrated. Since bypass flow (gw1) can have a strong impact on ET (because this water becomes unavailable to plants), the following calibration procedure is recommended when using the groundwater model. The user first calibrates annual streamflow volumes by varying gw1 and gw2 and subsequently calibrates using daily streamflow by adjusting m, K, and gw2 while holding gw1 constant.

_Objective function_: Historically, we have used Nash-Sutcliffe efficiency as the objective function. However, this measure tends to emphasize correspondence between peak flows. If low flow is an issue, you might want to run two separate calibrations; one where high flow periods are used and a second where low flow periods are used. Further, taking the log of the streamflow values before computing the objective function can reduce peak flow dominance. In the calibration procedures, there are different objective functions that can be used to quantify the degree of correspondence between observed and modeled streamflow. It is up to you to base your selection of parameter sets on the performance described by one or more of the objective functions.

_Temporal resolution_: RHESSys can output modeled streamflow at a daily, monthly, or yearly timestep. The calibration interface also gives you the option of aggregating streamflow by a given number of days. This allows you to calibrate at different intervals (i.e. weekly, over 3 days, etc...). You may want to employ this strategy when the model is reasonably capturing total streamflow over a period of time (monthly or yearly) but unable to match the daily pattern.

At minimum, you should calibrate the model for at least one year to account for seasonal differences that occur annually. The finer the temporal resolution you calibrate at, the shorter the time period you can generally calibrate over. For example, daily calibration over 1 year, monthly calibration over 5 years, or annual calibration over 10 years.

_Calibration time period_: When choosing a time period to calibrate on, you should consider the history of the watershed you are modeling. You want your modeled landscape to resemble the actual watershed as closely as possible, so that streamflow predictions from the model are the result of the same conditions under which observed streamflow happened. For example, if you use a period in the observed streamflow record when the watershed was in a state reflecting mature vegetation, free of disturbance (fire, harvesting, roads), you would compare it with predicted streamflow from an undisturbed, mature model. This is perhaps the easiest scenario to calibrate on, as watershed conditions will only be subjected to seasonal changes rather than additional outside factors such as disturbance. You may also want to consider seasonality in choosing the calibration period. It may be more appropriate to work with a water year (divides the wet-weather season from one year to the next; Oct. 1 – Sept. 30 is widely used in the US) than a calendar year, to keep peak and low flow periods intact.

RHESSys is driven by climate inputs. Precipitation and temperature data from the base station are modified based on zone elevation, slope and aspect relative to the climate station. Zone processing also generates climate data not available from the climate station (i.e. zones will estimate radiation fluxes if they are not available). Therefore, it is useful to calibrate across a range of climate periods, i.e. a warm, average, and cool year, to address the ability of the model to respond to the climatic extremes of the environment being modeled.
Antecedent soil moisture should be allowed to stabilize by running the model for approximately 1-2 years before calculating efficiency. Allow the model to run for 1-2 years before you use the model results (i.e. if you are calibrating daily over 1 year, your total simulation will consist of at least 2 years, 1 year for soil moisture to stabilize followed by 1 year of calibration). You would begin printing (TEC event) results in the second year. Parameter ranges: Values for each of the hydrologic parameters will generally fall within the following ranges:

Parameter  & typical range    
 m	.01 - 20    
Ksat0	1 - 600    
gw1	.001 - .3    
gw2	.01 - .9

In order to generate an adequate sample across the full range for each parameter, values from .001 - .01, values from .01 - 1, and values over 1 should be generated separately. The m and K parameters are multipliers on the initial values set for m and K (values assigned to the m and K maps).

Calibrating is an iterative process that requires refinement as you go along. Start by testing sets across the full range of possible values. The range tested should be progressively restricted as a pattern emerges indicating the reasonable range for each parameter for the watershed being modeled.

_Calibration process _   
You will set up the calibration for a water year of average precipitation and temperature. The watershed used in these exercises has never been harvested and is typical of an old growth, homogeneous Douglas fir forest; therefore, the model reflects the same conditions.    
You should have copied the ascii text file obs.dw8_wy63_01 (reflects daily w8 observed streamflow from Oct. 1, 1963 through Sept. 30, 2001) into your obs file. By convention, all observed files should begin with the prefix obs. It is also useful to indicate the time period of the observed file in the name, for documentation purposes.
The observed streamflow file is a list of total daily streamflow values in mm (normalized by basin area). Each entry includes the date and streamflow in mm for each day in the record. Creation of the observed streamflow file usually requires some preprocessing to get it into the necessary format. Use a statistical program such as R or Excel to check the observed streamflow file for inconsistencies and convert the data into the necessary format. Streamflow must be in millimeters per day. The file should have columns for the year, month, day and streamflow (mm), with the appropriate headings at the top, followed by the entry for that day, for example:    
year month day w8_obs_flow(mm) 1963 10 1 0.091460768    
Save this data as a text file (if necessary, make sure to remove the .txt extension and covert from DOS to UNIX format with dos2unix).

This step will only be necessary after you run multiple calibrations for a project.  However, this step has already been done for the  tutorial data, so you do not need to execute this command for these exercises.  This is for future reference.      
When you run calibrations, you will generate multiple calibration result data files (multiple eff files, each with n, i.e. 25, number of results).  However, you will want to have all of the results in one file when you analyze them.  You can bind multiple files together in R with the rbind command, for example:    
R> NewFile = rbind(read.table(“eff.tut1”, header=TRUE), read.table(“eff.tut2”, header=TRUE))

To view a summary for each of the variables and see the min and max for each: R> summary(effwy)    
You can now sort the results to determine which parameter sets produced the highest efficiencies, which produced streamflow closest to observed, etc...    
R> effwy.ord = order(effwy[,"eff"])    
R> effwy.sort = effwy[effwy.ord,]    
R> effwy.sort    
This will return a permutation that rearranges the table by efficiency, in ascending order. The screen will scroll through all the results, so if this is a long file you may not want to display the entire record. You may only want to look at results with the highest efficiencies.

Print just the parameter sets that produced an efficiency over 0.70:    
R> effwy.best = subset(effwy.sort[effwy.sort$eff >.7,])    
R> effwy.best    
Use a scatter plot to display the results of the RHESSys result file eff.w8wy (called effwy after read into R) in order to determine the range of values producing the best efficiencies for each parameter. To plot the efficiency results for each parameter:    
R> plot(effwy$m, eff$eff)    
The scatter plot pattern illustrates the range of values that produce the best efficiencies for each parameter. Generally, values producing above .70 efficiency can be used as a guide to restricting the range for refining the calibration. Also plot K, gw1 and gw2.    
Repeat this process with eff.w8sum to see how the parameter range was restricted and used to determine the 'best' parameter set range produced by these runs based on both a high efficiency and correspondence between modeled and observed streamflow totals.    
Quit out of R:    
R> q()    

## Basic Run    
In order to get a feel for how changing the hydrologic parameter values affects modeled streamflow prediction, run RHESSys to produce output (for the same time period used in calibration) and plot modeled and observed streamflow (follow the RHESSy User Interface instructions to create basin_daily output). Choose a parameter set (or two) from the calibration result data file (the eff file) that appears to have low correspondence to observed streamflow (output from some ‘high’ performing parameters has already been provided for you).

To run RHESSys and generate output, start the RHESSys User Interface from within the scripts directory:    
Enter the necessary information, using the m, K, gw1 and gw2 parameter set you chose from the calibration result data file (eff file). You can only run one parameter set at a time.    
Use the tecfile you created in module II named tec.tutorial, which tells RHESSys to start printing results on Oct. 1, 1979.    

Be sure to start the simulation 1 year before the date you want results to begin being printed (to allow antecedent soil moisture to stabilize), and end the simulation 1 day after the last day you want output for (you want output from 10/1/79 through 9/30/80).  
  
Choose daily basin output, and make sure RHESSys is in dynamic mode.    
It is useful to give the output file an identifying name, for example, including the parameter values in the prefix (i.e. m1k10) so you know what parameters were used to produce that result file.    
The optimization metric tends to focus on peak streamflow correspondence; therefore, it is useful to actually look at hydrograph correspondence to determine which parameter set produces streamflow that most closely matches observed streamflow (a file of observed streamflow for the calibration water year has been provided – obs.wy79_80dw8). When choosing an ‘optimal’ parameter set from a number of sets that produce similar statistical results, you should look at how well modeled streamflow response matches observed peak flows, low flows, and recessions. Output from three of the ‘best’ parameter sets determined from previous calibration procedures has been provided for you (m1k16_basin.daily, m1k19_basin.daily, and m1k23_basin.daily).    
On the same graph, plot modeled streamflow from the output you generated with modeled streamflow from one of the output files provided for you to see streamflow response to different hydrologic parameter sets. Then add observed streamflow to the hydrograph and assess how well the modeled streamflow corresponds with observed streamflow.

First, read in your new result file, one of the provided output files, and the observed streamflow file into R with the read.table command:    
R> par_set = read.table("result_basin.daily", header=TRUE)    
R> m1k23 = read.table("m1k23_basin.daily", header=TRUE)    
R> obs = read.table(“obs.wy79_80dw8”, header=TRUE)    
You must generate a file of dates in order to plot this as a time series:    
R> dates.wy7980 = as.Date(paste(m1k23$year, m1k23$month, m1k23$day, sep="-"))    
(you can look at the new file by typing dates.wy7980 at the prompt)    

Now, graph modeled streamflow from both output files with observed streamflow:    
R> plot(dates.wy7980, par_set$totalstreamflow, type="l", col="green")    
R> lines(dates.wy7980, m1k23$totalstreamflow, type="l", col="red")    
R> lines(dates.wy7980, obs.wy79_80dw8$obs, type="l", col="blue")    

You may want to plot streamflow from the three output files provided, and analyze the hydrographs to determine which parameter set produces streamflow that most closely matches observed streamflow. This is how you would choose the parameter set you would use for your final simulation and to generate the temporal and spatial output you are interested in for your research project.    

#### Generating patch output    
You already have daily basin output for your chosen parameter set from a previous simulation. Another run is needed to generate output that can be visualized spatially. For this run you will generate patch output.
There are typically many patches in a landscape representation. Printing out data for every variable for every patch on a daily basis over the course of a year would create very large files. Therefore, it is best to determine a particular time period you want to look at results for, either 1 day or 1 month. For example, if you want to look at the spatial distribution of spring and summer soil moisture, you may want to print patch output just for the months of April and August. Average soil moisture deficit is one of the output variables in the patch_monthly output file.

Create a new tecfile in the tecfiles directory that will print monthly output just for April and August, that you will use in combination with the command line option for patch output:    
1980 4 1 1 print_monthly_on    
1980 5 1 1 print_monthly_off    
1980 8 1 1 print_monthly_on    
   
Use the final chosen parameter set. Use the same start date, but change the simulation end date to 1980 9 1 1 to end the simulation 1 day after the end of August, as you want output to end after the month of August. If you do not end the simulation there, patch results will also be printed for the month September.   
 
Instead of basin output, this time you will choose patch output. You will view the patch output spatially in the next module.    
Important Note: when interested in output for different spatial scales (i.e. basin and patch output) from the same run, keep in mind the time period you want to print results over and the resulting data that will be written to the output file. For example, if you chose both basin and patch output as command line options in the same run, using the following tecfile for that run:    
1979 10 1 1 print_daily_on    
1979 10 1 2 print_monthly_on    
you would end up with the basin.daily and basin.monthly output you probably wanted, but you would also end up with very large patch output files for every patch in the basin over every day and month of the run. Instead, it is necessary to make two runs, one for the time period you want basin output, one for the time period you want patch output. Exception, if you were interested in output from just one patch over every day of the run, you could choose both basin and patch output in the same run, using the same tecfile. Output from these patch files would be manageable.