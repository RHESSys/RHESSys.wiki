## TEC File Instructions and Format

# Tecfile (Temporal Event Control File)    

1. [About](#about)    
    [Events](#events)
2. [Using the TECfile in conjunction with an Output Filter](#use-with-output-filter)    
3. [TECfile Rules](#tecfile-rules)    
4. [TECfile Event Options](#tec-event-options)    
5. [Additional Information](#important-notes)    


#### About
RHESSys is structured as an event driven simulation, where most of the process modeling occurs between events. RHESSys event execution is based on a _Temporal Event Control_ or **TEC** file which must be specified on the command line as an input file. TEC events are used to specify printing _hourly, daily, monthly, yearly_ and _state-of-the-world output_ options, _redefinition of state variables_, and _redefinition of water flow routing_. The TEC file, as its name may imply, is not used to specify the modeling of certain processes, but is used to specify when certain types of events happen.

Simulation Timing - RHESSys continues to simulate daily and hourly routines between the events specified in the TEC file. At present, RHESSys performs most of its processes at a daily time step with the exception of climate simulation. Radiation estimation routines execute at an hourly timestep and then are summed to give daily radiation values. All other routines execute at a daily time step. The structure exists, however, for other hourly, monthly or yearly routines to be incorporated in the future. At present, there is a set of routines which execute at the beginning of the day, a set of routines which execute hourly and another set which execute at the end of the day.

RHESSys simulation begins on the command line start date and runs on a daily or hourly timestep (depending on the process being simulated) through the end date on the command line - and the TEC file events determine when to perform an action during the simulation (i.e. print out results). The simulation continues until the next TEC event (e.g. print daily output) and then executes the TEC command. Once finished with the TEC command, RHESSys simulation continues until reaching either another TEC event or the end date. If there are no events specified in the TEC file (i.e. no printing events), the simulation simply proceeds from the start date to the end date specified on the command line, without printing any results. No events in the TEC file is not normal operation - if no print events are included in the TECfile, then results will not be printed to an output file. Also, a TEC event must be included for each temporal level of results desired (hourly, daily, monthly, yearly), i.e. if daily AND yearly results are desired, then the **print_daily_on** and **print_yearly_on** TEC events must both be included.    

#### Use with [Output Filter](https://github.com/RHESSys/RHESSys/wiki/Output-Filtering)    
ℹ️ Note: when using an Output Filter, the temporal timestep specified in the Output Filter MUST be accompanied by the corresponding temporal TEC event, i.e. if monthly is the specified temporal timestep in the Output Filter, the TECfile must include a print_monthly_on event.    

**The following output filter file with these 2 filters - basin daily & stratum monthly:**    

    filter:     
      timestep: daily    
      output:    
        format: csv    
        path: "../out"    
        filename: "XXX_basin_daily"    
      basin:    
        ids: 1    
        variables: hill.gw_Qout, patch.streamflow, stratum.epv.proj_lai    

    filter:     
      timestep: monthly    
      output:    
        format: csv    
        path: "../out"    
        filename: "XXX_stratum_monthly"    
      stratum:    
        ids: 1    
        variables: totalc, height     

**Requires that daily & monthly events are included in that simulations corresponding TECfile:**    

    2015 10 1 1 print_daily_on
    2015 10 1 2 print_daily_growth_on
    2015 10 1 3 print_monthly_on    


[Back to top](#tec-file-instructions-and-Format)    

#### Events    
Simulation of a particular set of routines (i.e. start of the day, hourly, and end of the day routines) is hierarchical. All world execution routines (e.g. _world_daily_I_ - start of the day) call subroutines in their child containers (e.g. _world_daily_I_ calls _basin_daily_I_ which calls _hillslope_daily_I_,...,etc.). Temporal events refer to events which initiate a change or new processes in the simulation sequence. Events currently implemented are shown in the table below. Numerous options can be specified and all options must be preceded by the date (year month day hour) on which the event needs to occur.


The _tecfile_ tells RHESSys when certain events occur. An event may be: A) when to start or stop generating output for a specific temporal aggregation, or B) a redefinition of the state variables (i.e. removal of vegetation due to harvesting or fire), or C) redefinition of land use (i.e. in the event of development, inclusion of roads).  
   
* Temporal events occur dynamically while a simulation is running    
* Tells RHESSys when to print results to an output file (start and/or stop date)    
* Used to redefine the worldfile: dynamic disturbances, changing state variables at a specific point in the simulations (e.g. reduction of carbon stores to simulate fire)    
* Used to output conditions of all state variables at any given point of the simulation (used to spin model up for use in subsequent simulations)    
* Can be used to redefine the flowtable: changing drainage topology, use to simulate road, sewer network construction 

TEC events are used to specify printing at an hourly, daily, monthly, or yearly timestep. The tecfile does **NOT** specify the level of **spatial** processing or spatial aggregation for the output (i.e. average basin conditions, or the condition of a single hillslope, patch, or stratum). **Spatial** outputs are determined with options on the RHESSys command line or in an Output Filter (one or the other) when you run a simulation. Rather, the _TECfile_ tells RHESSys when: (a) something should occur (i.e. date to start printing out results or redefine the structure of something), and (b) the level of aggregation it should occur at (i.e. daily or monthly).   

The TECfile is simply a text file of temporal events. Events in the TECfile must be listed in order of execution. Only one event per line is allowed. The format for events in the TECfile is as follows: 

#### TECfile Rules:
1. Events must be listed in order of execution
2. Only one event per line is allowed, no blank lines are allowed
3. The format for events in the TECfile is as follows:
		Year Month Day Hour Printing_event

4. When executing several printing events that start on the same day, the events must be sequential. AND - Two events cannot be scheduled to happen at the same time. Therefore, if you have two printing events scheduled on the same day, make the first printing event start on hour 1, the second on hour 2, etc..., for example, in this TECfile the first three events occur on the same day, so the date is differentiated by the hour:

	1979 10 1 1 print_daily_on    
	1979 10 1 2 print_daily_growth_on    
	1979 10 1 3 print_monthly_on    
	2005 9 30 1 output_current_state    

By convention, TECfiles generally begin with the prefix tec followed by a user defined by name (i.e. pertaining to your project or task), for example: tec.spinup, tec.redef.    

The TECfile can be generated in a regular text editor by hand, or [Tecfile building tools](https://github.com/RHESSys/RHESSysIOinR/wiki/Input-Files#tecfile) in the [RHESSysIOinR](https://github.com/RHESSys/RHESSysIOinR) package can be used.    

[Back to top](#tec-file-instructions-and-Format)    

### TEC Event Options    

|TEC Event|	Description
|-------------------|-------------------------------|
print_daily_on|	Begin daily printing for regular or custom output
print_daily_off|	End daily printing for regular or custom output
print_daily_growth_on|	Begin daily growth printing for regular output only
print_daily_growth_off|	End daily growth printing for regular output only
print_yearly_on|	Begin yearly printing for custom output only
print_yearly_off|	End yearly printing for custom output only
print_monthly_on|	Begin monthly printing for custom output only
print_monthly_off|	End monthly printing for custom output only
print_hourly_on	|Begin hourly printing for regular or custom output
print_hourly_off|	End hourly printing for regular or custom output
print_daily_csv_on|	Begin daily printing in comma delimited format for regular output only
print_daily_csv_off|	End daily printing in comma delimited format for regular only
print_daily_csv_growth_on|	Begin daily growth printing in comma delimited format for regular output only
print_daily_csv_growth_off|	End daily growth printing in comma delimited for regular output only
roads_on	|Begin road construction
roads_off	|End road construction
redefine_world	|[Redefinition of worldfile state variables](https://github.com/RHESSys/RHESSys/wiki/Redefining-the-worldfile)
redefine_world_multiplier|[Redefine strata variables by a percentage](https://github.com/RHESSys/RHESSys/wiki/Implementing-forest-thinning-%5C--insect-mortality)
redefine_world_thin_remain|[Redefine strata for forest thinning](https://github.com/RHESSys/RHESSys/wiki/Implementing-forest-thinning-%5C--insect-mortality)
redefine_world_thin_harvest|[Redefine strata for forest thinning](https://github.com/RHESSys/RHESSys/wiki/Implementing-forest-thinning-%5C--insect-mortality)
redefine_world_thin_snags|[Redefine strata for thinning/mortality](https://github.com/RHESSys/RHESSys/wiki/Implementing-forest-thinning-%5C--insect-mortality)
redefine_strata	|Redefinition of strata (e.g. needed logging event)
[output_current_state](#output-current-state-event)|	Outputs a new worldfile of the current state of the world,<br>appended by the date of this event and the identifier <em>.state</em><br>(i.e. hja30m.world.Y2015M9D30H1.state)

[Back to top](#tec-file-instructions-and-Format)    

#### Important Notes    
The TECfile should not contain any blank lines. This will interfere with the parsing of the file and a run-time error may occur. Please make sure there are no blank lines, especially those at the end of the file.    
The **print_X_on** and **print_X_off** events control the flow of output in RHESSys. They will tell RHESSys to print data to the temporal output files (hourly, daily, monthly, yearly) for the spatial levels in the hierarchy included on the command line (basin, hillslope, zone, patch, stratum), i.e. -b on the command line, or _basin_ designated as the level in an Output Filter, accompanied by a print_daily_on event in the TECfile will yeild Basin Daily results. These print options also control the temporal level of output data aggregation. That is, print_yearly_on will start the printing of yearly accumulated data for the spatial level designated either in the Output Filter or on the command line.

The roads_on TEC event switches on routing of subsurface throughflow and overland flow via the road network. Prior to roads_on, roads are ignored in flow routing. Flow routing uses a flow_table to determine the pattern of flow across the landscape. Roads can potentially alter this pattern. When a road_on command is given; RHESSys reads in a new flow_table with a specific name. The name of the new "roads_on" flow_table must be the flow_table name that was specified on the command line appended by the date of the road event using the following format:

flow_table_name.**Y**year**M**month**D**day**H**hour    

e.g. if new road construction is desired to occur Jan. 16, 1998 and the original flowtable is called HJA30m.flow, RHESSys will search for the file called:

HJA30m.flow.Y1998M1D16H1 

The algorithms used for routing associated with a road network is described in . The event roads_off switches the routing back to the initial flowtable.

The events redefine_world and redefine_strata implement a user-controlled change to the landscape. This does not change the spatial containment hierarchy, it merely redefines strata types and the state of the world. That is, a land-use change such as logging is implemented in this way. **redefine_strata** and **redefine_world** assume input of a stratum or worldstate definition file. For redefining the stratum, this file must be named by the worldfile name appended with str. Both files can also be generated using the RHESSysPreProcessing package.

##### Output current state event
The _output_current_state_ event outputs the current state of the simulation as a new worldfile and reflects the state of the world at the particular point in time it is output (i.e. if RHESSys is run for 100 years and there is an output_current_state event at the end of the 100 years, then the resulting worldfile will reflect the state variable values attained after 100 years of processing). The resulting worldfile may then be used as input to another RHESSys simulation, so that the new simulation starts from that point of processing that has already occured. When outputting the current state of the world, RHESSys will output the new worldfile using same name as the input worldfile specified in the simulation  - but include the output_current_state event date specified in the TECfile as an extension to the new worldfile, along with the word state, i.e. if the original worldfile used in the simulation is HJA30m.world and there is an output_current_state event in the TECfile for Sept. 30, 1980, then the new resulting worldfile will be "HJA30m.world.**Y**1980**M**9**D**30**H**1.state. The new worldfile will be printed to the same directory from which it read in the original worldfile for the simulation. You may want to change the name to HJA30m.world.su    

[Back to top](#tec-file-instructions-and-Format)    