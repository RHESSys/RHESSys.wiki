# Changes for RHESSys version 5.18
## Definition files
Definition files (i.e. veg_douglasfir.def) are now read by exact parameter name rather than by expected line position as in versions prior to rhessys5.18.

For additional information and tools to correct existing def files, see the [Default Files](https://github.com/RHESSys/RHESSys/wiki/RHESSys-input-files#default-files) section on the [RHESSys Input Files](https://github.com/RHESSys/RHESSys/wiki/Definition-Parameter-Files) page.

## Worldfile
The header information is now in a separate header file. Grass_to_World will now produce two files:
* a worldfile containing all of the state variables and assigned values (i.e. world.example)
* a header file containing the paths/names of all the definition and climate files (world.example.hdr)

Further discussion and instructions can be found at:

## Output
RHESSys5.18 outputs all input definition file parameter information. In addition to the usual temporal/spatial output files (i.e. example_basin.monthly, example_grow_patch.daily), an output file for each input hillslope, zone, land use, patch, and strata definition file used in a simulation will be written.

For more information and strategies to manage the additional output: