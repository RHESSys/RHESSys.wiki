# Initializing vegetation using the target-driven approach

This is an alternative to [LAI-read](https://github.com/RHESSys/RHESSys/wiki/Redefining-the-worldfile) and/or traditional [spin-up](https://github.com/RHESSys/RHESSys/wiki/Calibrating-and-running-RHESSys#model-spin-up) methods. See Hanan et al. 2017 (in prep.).

In past versions of RHESSys, users could choose between two methods for initializing vegetation carbon and nitrogen stores: 1. they could spin up these pools from zero until they are stable (i.e. [spin-up](https://github.com/RHESSys/RHESSys/wiki/Calibrating-and-running-RHESSys#model-spin-up)). This method however assumes the vegetation across the entire watershed has reached maturity and is the same age, or 2. users can use [LAI-read](https://github.com/RHESSys/RHESSys/wiki/Redefining-the-worldfile) to initialize carbon pools based on remote sensing data. LAI-read uses allometric tables (with ratios derived from literature) to initialize carbon/nitrogen stores from an LAI image. However, this approach can be problematic. Allometric relationships are species and region specific and may not be available for the study site. Further, allometric relationships are approximate and this approximation does not guarantee that the resulting combination of plant component carbon and nutrient stores will be stable. Users frequently find that vegetation initialized using LAI-read are unstable (decline – sometime to zero) when the model is run using dynamic vegetation growth following spin-up. 

The new approach merges the two existing methods for initializing vegetation carbon and nitrogen stores where one or more real vegetation parameters, derived from a spatial data layer (e.g. LAI from TM or MODIS, stem wood or total biomass from LiDAR, or even stand age maps etc.) are used to define targets for each patch. The model then runs in a spin-up mode that tracks C & N stores for each patch separately until they reach their target. Once all patches have reached their target, the model outputs a world state that includes the appropriate C and N stores for all patches, which can then be used to initialize subsequent simulations. 

## To run in spin-up mode, users will need:

1. A spin-up target file that lists targets for each patch, stored in the tec directory (see example). This is created using an LAI (or other vegetation data layer) in ascii format, along with patch and hillslope maps. Note: users can include one or more targets. When running with multiple targets, each patch will spin up until all targets have been met. There is an R script in rhessys/utils/Rutilities that users can modify to create their target files using ascii data layers. Current targets that RHESSys is set up to process include:
* LAI
* Stemwood C
* Stand Age

The header for the target file should list:
* The number of strata in the worldfile
* The number of targets (e.g. LAI, stemwood, etc.)
* List each target that is used (on consecutive lines)

Example:

<img src="https://cloud.githubusercontent.com/assets/4107356/26176014/87f093d0-3b09-11e7-92a1-fe96ec854fcf.png" width="400" height="650" />

2. A spinup def file (stored in the defs directory). This includes 2 parameters:
* Max years = the maximum number of years to allow the spin-up to run (e.g. 200 years), generally corresponds with the fire return interval for the ecosystem
* Tolerance = . how close the modeled value should come to its target before the target is considered to be met.

Example:

<img src="https://cloud.githubusercontent.com/assets/4107356/26176018/89e9d566-3b09-11e7-84db-23b7b7f9a36c.png" width="400" height="125" />

3. Near the end of the command line (before -g -b, etc.) a the following:
-vegspinup ../path_to_target_file_location

4. Separate worldfile that includes a spinup_default_ID (with the appropriate ID number) at the stratum level (under each line that defines the veg_parm_ID).

5. Separate worldfile header that includes your spinup def file (and appropriate path)

Example:

<img src="https://cloud.githubusercontent.com/assets/4107356/26176013/8639f4be-3b09-11e7-9c31-fe6d5cd92f2c.png" width="400" height="300" />

When all patches have met their targets, or reached the maximum number of years, RHESSys will output a worldfile with the correct C and N stores for each patch. 

## Important notes:
* When you are running in spinup mode, you should not include output_world_state in the tecfile, because this will output a worldfile that includes C and N stores assuming the entire basin was spun-up the full length of time. In spin-up mode, RHESSys will automatically output a world state that includes homogeneously aged patches.

* On the command line, you must set your end date to be a full year longer than the max years defined in your def file (otherwise RHESSys won't output a world state, and you will have to redo your spinup run). 