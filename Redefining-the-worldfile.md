<a name="top"></a>
1. [Homogeneous redefine with AWK script](#instructions-for-applying-homogeneous-changes-to-an-existing-worldfile-with-awk)    
2. [Heterogeneous redefine with a Redefine Worldfile](#instructions-for-applying-spatially-heterogeneous-changes-to-an-existing-worldfile-using-a-redefine-worldfile)    
3. [LAIread program](#instructions-for-altering-stratum-vegetation-state-variable-values-in-an-existing-worldfile-using-the-lai-read-program)    
4. [Partial Redefine of biomass (i.e. thinning, insect mortality)](https://github.com/RHESSys/RHESSys/wiki/Implementing-forest-thinning-%5C--insect-mortality)

RHESSys allows the user to redefine the state of the world. This may be useful if, for instance, the user wants to change characteristics of the world, or add new development or other land use scenario in the middle of their RHESSys simulation. When creating a redefine template file for redefining the world, the user can specify which state variables they want to change and which state variables they want to maintain from the current state of the world. When using grass2world (_g2w_) to generate an input file for a world redefinition, the same basic organization of the template file is used. However, the header must be omitted and values of all state variables for all levels that are to be maintained must be changed to -9999. grass2world must be run with the -nh option to signify that input of header information from template file should be ignored.

## Instructions for applying _homogeneous_ changes to an existing worldfile with AWK        
(This method will apply the same change to all instances of the state variable being altered)    
To make a homogeneous change to worldfile state variables (i.e. reducing all vegetation carbon and nitrogen stores evenly across the landscape to simulate complete clear cutting or complete fire, or simply changing the default ID of a state variable for purposes of changing something like the soil type), you can use the AWK program to make changes to worldfile state variables. So in this case, running g2w to create a redefine template is not necessary.    
Write a text file containing an Awk command script to make the wanted changes to the worldfile state variables of interest. I’ve included an example here to change the soil type:

{a = 0;}
($2 == "soil_parm_ID") {printf("%f %s\n",$1=4,$2); a=1;} (a == 0) {printf("%s %s\n",$1,$2);}

This Awk command searches the second column ($2) of text in the worldfile for each instance of the state variable called “soil_parm_ID” ($2 == "soil_parm_ID"), then changes the value in the first column ($1) to the new value supplied ($1=4), in this example, to a 4. To use this Awk script to change the _soil_parm_ID_ to a different soil type, simply edit the number (i.e. $1=4) to reflect the soil type ID that corresponds to the type you want (the number will need match the _patch_default_ID_ in the soil definition file that you want to use).    
Note – also be sure to include (change) the new definition file name of the new soil type in the existing worldfile header.    
For example, your current worldfile state variable for the soil type is 3 (_soil_parm_ID_), which corresponds to the  _soil_sandyloam.def_ definition file (with a _patch_default_ID_ of 3) - you use the above Awk script to change the worldfile soil type state variable to 4, which corresponds to the _soil_siltyloam.def_ definition file (with a patch_default_ID of 4) - so you will also need to change the definition file name in the header so that it looks for soil_siltyloam.def instead of soil_sandylaom.def, i.e. in the worldfile header:    
change: ../defs/soil_sandyloam.def    
to:     ../defs/soil_siltyloam.def

Partial example of reducing the vegetation carbon/nitrogen stores (under stratum level):    

($2 == "cs_leafc") {printf("%f %s\n",$1*0.5,$2); a=1;}    
($2 == "cs_dead_leafc") {printf("%f %s\n",$1*0.5,$2); a=1;}    
(continue the list for each of the state variables under the stratum level)

This Awk script will reduce the state variables “cs_leafc” and “cs_dead_leafc” by 50% ($1*0.5). You could edit the 0.5 to a different value to reduce/increase the values in an existing worldfile (i.e. to reduce all C/N stores to zero, you would simply edit the number to 0).

We have a library of Awk scripts already written for the purposes of making changes to different worldfile state variables. 

To invoke the Awk program, at the command prompt in a shell window (Mac/Unix), type:(format)    
U> awk –f file_name.awk < existing_worldfile_name > new_worldfile_name    
(example)    
U> awk –f changeCN.awk < world.name > world.name.changeCN    
```(where changeCN.awk is the list of Awk commands with your desired changes to state variables, world.example is the worldfile you want to make changes to, and world.name.changeCN is the new output worldfile that has been changed)```

Note – have a look at the value of the state variable in both the old & new worldfiles to make sure your desired change occurred.

[Back to the top](#top)

## Instructions for applying spatially _heterogeneous_ changes to an existing worldfile using a ‘Redefine Worldfile’        
(Use this method when change is desired in only partial areas of the watershed - or introducing variation of some sort)    
To make spatially heterogeneous changes to worldfile state variables (i.e. land use changes in just selected areas of the watershed, or a vegetation species change in certain areas, or introducing multiple climate base station inputs), you can use a redefine worldfile.    
Create the redefine worldfile with a modified template. This template does not include a header, but does include each level of the spatial hierarchy and it’s associated state variables (also see [new functionality](https://github.com/RHESSys/RHESSys/wiki/RHESSys6.0-new-functionality#redefine) regarding optional state variables in a redefine).    
Each level of the spatial hierarchy in the redefine template must still be defined by the same associated map used to create the existing worldfile, i.e. _world, _basin, _hill, _zone, _patch, _canopy_strata (or _stratum in older versions). Specify which state variables are to change and which state variables are to maintain the present values from the existing worldfile.    
All state variables for which you want to maintain present worldfile values must be defined with the value -9999 ([new functionality](https://github.com/RHESSys/RHESSys/wiki/RHESSys6.0-new-functionality#redefine) - **_optional_** state variables not being changed no longer need to be included and defined by -9999 as of rhessys6.0 version). The -9999 values tell RHESSys to keep the values from the existing worldfile (for example, you want to maintain the stable C/N values attained in the ‘spin-up’ process). For state variables where you want to make a change, define the state variable with the new information (i.e. a new spatially heterogeneous map).    

Here is one example. To introduce developed (i.e. urban) areas in parts of the watershed, make a land use map in GRASS (or GIS of choice) that includes both the developed and the undeveloped (i.e. forested) areas. Assign the developed areas a developed land use ID (the landuse_default_ID in the associated developed land use definition file), and assign a value of -9999 to all undeveloped areas. The -9999 will tell RHESSys to maintain the existing ID in those areas. Create a second map that will indicate imperviousness (or permeability). For example, you may want to leave all undeveloped (forested) areas completely permeable, but want to reduce permeability in the new developed (urban) areas by 75%. Assign all the developed areas a value of 0.25 (indicating that these areas are only 25% permeable), and assign all undeveloped areas -9999 to maintain the existing permeability of those areas.    

In the redefine template under the _patch level, use the new land use map to define the state variable landuse_default, and the new impervious map to define the state variable Ksat_vertical. Example partial redefine template format for the patch level as follows:

_patch patchmap 1    
x value -9999    
y value -9999    
z value -9999    
soil_default_ID value -9999    
landuse_default **mode _land_use_map_**    
a_area value -9999    
slope value -9999    
wetness_index value -9999    
Ksat_vertical **mode _impervious_map_**    
m value -9999

Generate the redefine worldfile in the RHESSysPreprocessing R package, using the [world_redefine](https://github.com/RHESSys/RHESSysPreprocessing/blob/master/R/world_redefine.R) function    

    To create a redefine worldfile with the old GRASS method (no longer supported as of rhessys6.0) -     
    Run g2w (Grass to World) to create a redefine worldfile. As the redefine template does not include 
    the header, you must give g2w the ‘no header’ option:    
    G> g2w -nh -t template.redefine -w world.example.Y2000M10D2H1

This will give you a new redefine worldfile written to the directory you specified and given the name you specified with the world_redefine function **worldfile** option (or if using g2w, the –w option on the command line). This is a redefinition worldfile and will not have a header. If you open it up, you should see the value of -9999 for all state variables except those you defined with new information. The redefinition worldfile must have the same name as the existing worldfile that you will be changing, followed by the date extension designating the day the redefine will occur.    

### Apply the redefinition worldfile 
Redefinition worldfiles can be used to apply changes during the course of a simulation (i.e. simulation is run for 10 years, redefine_world event is used to cut vegetation, and simulation continues to run another 20 years), or use the redefinition worldfile in a very short simulation in order to incorporate the new information into the existing worldfile you want to change - and generate a new changed worldfile as the input worldfile for subsequent simulations.    
1. A redefinition worldfile **must** include a date extension on it, i.e.   
name_prefix.world.Y####M##D##H#    
example.world.Y2015M8D15H1        

* Format for the date extension is Year, Month, Day, Hour (**Y**_year_**M**_month_**D**_day_**H**_hour_)    
* Redefine worldfile must be in the same directory as the simulation worldfile    
* When a redefine_world tec event is evoked - RHESSys identifies the redefine worldfile by the inclusion of a date extension in the same directory as the simulation worldfile.        
* The worldfile you want to change and the redefinition worldfile must have the same name, or use the -redefn command line option if you want to give the redefinition worldfile a different prefix name from the worldfile you are redefining.    

Prefix|Worldfile|Redefine WF|command line<br>option needed|
------|---------|-----------|--------------------------|
Same  |example.world|example.world.Y2000M10D1H1|None|
Different|example.world|RedefVeg.Y2000M10D1H1|[-redefn](https://github.com/RHESSys/RHESSys/wiki/RHESSys-command-line-options#command-line-options-and-format) RedefVeg|

2. The [TECfile](https://github.com/RHESSys/RHESSys/wiki/Temporal-Event-Control-File-%28TEC-file%29) should include a redefine_world event that occurs on the date that matches the date extension on the redefinition worldfile, as well as an output_current_state event that will generate a new worldfile that includes the newly incorporated info.    
Example file - tec.redef:    
2000 10 2 1 redefine_world    
2000 10 3 1 output_current_state    
3. Run RHESSys to redefine the ‘world’ using the worldfile you want to change (i.e. world.example) and the tecfile with the redefinition command (tec.redef) on the RHESSys command line. Regarding the command line start and end dates of the simulation, recommend simply starting/running the simulation for the first day, redefining the world on the second day, then output the new worldfile on the third day, and end the simulation on the fourth day. That way all processes that update only once in a 24-hour period are able to complete, i.e. (on the command line):    
-st 2000 10 1 1 -ed 2000 10 4 1    
Just make sure the date extension on your redefine worldfile, the redefine_world and output_current_state event dates in the tecfile, and your RHESSys command line start and end dates correspond. For example, start the RHESSys simulation one day (on the command line), invoke the redefine_world TEC event (in the TEC file) the second day (which will match the date extension on the redefine worldfile), invoke the output_current_state TEC event(in the TEC file) on the third day, end the simulation at the fourth day (command line).

As a result, you will get a new worldfile that includes a date extension that matches the output_current_state event date in the TEC file (the third day of simulation), i.e.: world.example.Y2000M10D3H1 - this is the worldfile that you use to start subsequent spin up’s or simulations. Just change the name of this new worldfile so you don't have the cumbersome date extension included in the name (i.e. world.lairead).    
Note: make sure to edit the worldfile header so that it includes all the definition file names for any new data you have introduced. For example, in the above example for including developed areas, make sure you include the new land use definition file in the header along with the undeveloped land use definition file, i.e.

../defs/lu_undev.def ../defs/lu_developed.def

[Back to the top](#top)

## Instructions for altering stratum (vegetation) state variable values in an existing worldfile using the _LAI read program_    
(usually used to initialize stratum state variables based on an LAI image). 

I. Create an allometric table text file (i.e. allometric.txt)    
The first row of the text file is only one column – containing the number of entries, i.e. the number of vegetation types that will be included in the file – therefore, if you only have the two vegetation types Douglas fir and Red alder, then the number would be 2. Then a row will follow for each of the veg types, consisting of a value for 10 specific characteristics:    

|2| | | | | | | | | |
|------|---|---------|---------|---------------|-----------------|-------|--------|-----------|-----------|
veg_ID|sla|leaf:root|leaf:stem|stem:coarseroot|livestem:deadstem|cn_leaf|cn_froot|cn_livewood|cn_deadwood    
veg_ID|sla|leaf:root|leaf:stem|stem:coarseroot|livestem:deadstem|cn_leaf|cn_froot|cn_livewood|cn_deadwood   
  
Each of the successive rows in the allometric text file (a separate row for each vegetation entry) will include 10 values – one value used for each of the above columns headings for each vegetation type. While you will include a value for each column, you will not include the headings in the allometric text file.    

Column definitions:    
 1) vegetation ID – the stratum_default_ID in the vegetation definition file    
 2) sla – specific leaf area, found in the vegetation definition file    

Columns 3-6 are defined by allometric relationships and are DIFFERENT than what is in the vegetation definition file - which specifies NEW carbon allocation, while the lairead program requires values for the existing carbon allocation on a fully formed tree:    

 3) leaf:root - allometric relationship found in literature, assume if cannot find another value    
 4) leaf:stem - allometric relationship, varies by type, important to get from literature if possible    
 5) stem:coarseroot – allometric relationship found in literature    
 6) livestem:deadstem – allometric relationship found in literature    

Columns 7-10 reflect C:N ratio values; these you can base on the values in the veg def file:    

 7) cn_leaf - carbon to nitrogen ratio    
 8) cn_froot - carbon to nitrogen ratio    
 9) cn_livewood - carbon to nitrogen ratio    
 10) cn_deadwood - carbon to nitrogen ratio (same value of 333.333 can be used for all vegetation types)  

The resultant ‘allometric.txt’ text file will look something like this:    

```2```    
```1 1.83 0.0141 1.5 0.7071 40 82.4 50 333.3333333```    
```25 17 1.65 0.0268 1.8 0.5102 50 73.2 40 333.3333333```    
   
(first line with the number 2 indicates the number of vegetation type entries, the following two lines give the values for the associated vegetation elements)

II. You must have an existing worldfile (it can have values for the _stratum_ state variables or they can all be 0, it doesn't matter as these will change after applying the redefine worldfile created by lairead).    
Remember to list all the vegetation types you will be using in the worldfile header. Also, delete any space at the top of the existing worldfile, if spaces exist. (When a worldfile is made - one space is included by default at the beginning of the worldfile - just delete this space in a text editor so the first line of the worldfile begins with the first line of text) 

III. Create redefine worldfile with lairead    
Start GRASS    
Call the lairead command    
Complete the required fields    
Existing_worldfile - name of the worldfile to make changes to (-old option)   
Redefined worldfile name - output name to give to the redefine worldfile that will be created (-redef option)  
Allometric file name - text file of allometric values (see below) (-allom option)    
The hill, patch and zone maps are the same raster maps that you used to define those associated levels in the existing worldfile. The vegID map is a raster map of ID's for each of the different vegetation types you are defining in your watershed (must match the stratum_default_ID found in the associated vegetation definition file), and the LAI map is a map of corresponding LAI values for those vegetation types.    

For example, if you have three vegetation types (Douglas fir, Red alder, grass), then you would have a vegID map with a value of (ie.) 7 everywhere there is Douglas fir, 6 everywhere there is Red alder, and 2 everywhere there is grass. These ID values would also be used in the respective veg definition files. You would also have an LAI map with a value of (ie.) 8.2 where there is Douglas fir, 4.3 where there is Red alder, and 3.5 where there is grass.    

This will give you a new redefine worldfile with the name you specified on the -redef option on the lairead command line. This is a redefinition worldfile and will not have a header. If you open it up, you should see the value of -9999 for all state variables except those under stratum. Under the stratum level should be the new values based on the info you put into the allometric table. (The redefinition worldfile must have the same name as the existing worldfile that is being changed, followed by a date extension designating the day the redefine will occur.)

IV. Use the redefinition worldfile in a very short simulation in order to incorporate the new redefinition stratum values into the existing worldfile you want to change.    
1) Make sure both the worldfile you want to change and the redefinition worldfile have the same name, but the redefinition worldfile will also include a date extension on it, i.e.:    

world.example
world.example.Y2000M10D2H1
(format for the date extension is Year, Month, Day, Hour)

2) The tecfile should include a redefine_world event that occurs on the date that matches the date extension on the redefinition worldfile, as well as an output_current_state event for the following day that will generate a new worldfile that includes the newly incorporated info.   
 
Example file - tec.redef:    
2000 10 2 1 redefine_world
2000 10 3 1 output_current_state

Note that both the redefine worldfile (world.example.Y2000M10D2H1) and the TEC event redefine_world have the same date.

3) Run RHESSys to redefine the ‘world’ using the worldfile you want to change (i.e. world.example) and the tecfile with the redefinition command (tec.redef) in the RHESSys command line. Regarding the command line start and end dates of the simulation, recommend simply starting/running the simulation for the first day, redefining the world on the second day, then output the new worldfile on the third day, and end the simulation on the fourth day. That way all processes that update only once in a 24-hour period are able to complete, (i.e. start and end dates on the command line):

-st 2000 10 1 1 -ed 2000 10 4 1

Just make sure the date extension on your redefine worldfile, the dates for the redefine_world and output_current_state TECfile events, and your RHESSys command line start and end dates correspond. For example, start the RHESSys simulation one day (on the RHESSys command line), invoke the redefine_world TEC event (in the TEC file) the second day (which will use the same date used in the redefine worldfile name extension), invoke the output_current_state TEC event(in the TEC file) on the third day, end the simulation at the fourth day (RHESSys command line).

As a result, you will get a new worldfile including a date extension that matches the output_current_state event date in the TEC file (the third day of simulation), i.e.: world.example.Y2000M10D**3**H1.state - this is the worldfile that you use to start subsequent spin up’s or simulations. (And don't be confused that now you have two worldfiles with date extension, note the Day is different; one was used as the input (Day=2), one is your ouptut worldfile (Day=3). Just change the name of this new worldfile so you don't have the cumbersome date extension and .state included in the name (i.e. change to world.example.redef).    

(Note: this process will assign the stratum state variable in each patch/stratum across the landscape the same associated value (i.e. cs_leafc, etc... will be assigned the same value for the cs_leafc variable in every patch/stratum); therefore, recommend running at least a few years of ‘spin up’ with this new redefined worldfile to allow the vegetation to adjust spatially in response to its’ environment).

[Back to the top](#top)