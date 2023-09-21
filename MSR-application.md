Multi-Scale Routing Setup    
Author: Will Burke    
Date: Fall 2019     
(edited by and contributed to by Janet Choate)       

1. [How it works](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing)    
1. [Set Up](#set-up)    
1. [Generate MSR input files](#generate-msr-input-files)    
1. [Running RHESSys-MSR](#running-rhessys-msr)    
1. [Output](#output)    
1. [ASP rules file](#asp-rules-file)    

### Set Up    
  
-	Begin setup normally with a [template](https://github.com/RHESSys/RHESSys/wiki/Template) and associated input maps. Example templates are included with the RHESSys develop branch code download, in the util/templates/Standard directory, for both [standard](https://github.com/RHESSys/RHESSys/blob/develop/util/templates/Standard/template.new_tags) and [MSR](https://github.com/RHESSys/RHESSys/blob/develop/util/templates/Standard/template.msr) setups (the MSR example is set up for an overstory and an understory, i.e. two stratum, and uses an asp_rule map). 
-	Setup/modify/write your rules file ([see details](#asp-rules-file)). The “rules file” is needed for multiscale routing, and it defines the setups of patch families and the aspatial patches within them. A _rule ID_ will at minimum have the information on the number of patches in the patch family (_subpatch_count_), and the percent coverage of each of the constituent aspatial patches (_pct_family_area_). Additional information, to overwrite any information included in the template, can be included specifically for each patch, and basics such as the vegetation cover type should probably be included with any use of multiscale routing. See [term definitions](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing#terms) and [example rules file](https://github.com/RHESSys/RHESSys/blob/develop/util/Multiscale/Example.rules). Example rules file is included with the RHESSys develop code download in the util/Multiscale directory.
-	In the worldfile **template**, add a patch level state variable called “asp_rule” (insert before the state variable **lna**) and have it point to the input map or value being used to define your patch family rules. In this way either a single patch family rule, or multiple patch family rules for spatial variation can be used. Example use in template:     

|Worldfile State variable|Function|Constant value or Map|Use with|
|--------------|--------|---------------------|--------|
asp_rule       |value   | 1.0                 |Single rule, Rule ID 1 will apply to all patches/patch family's    
asp_rule       |mode    |[asprules_map](https://github.com/RHESSys/RHESSys/wiki/asp-rules-map)         |Multiple rules, spatial heterogeneity in patch family's throughout watershed    

### Generate MSR input files   

* Download and use the [RHESSysPreprocessing R package](https://github.com/RHESSys/RHESSysPreprocessing) to generate the [_worldfile_](https://github.com/RHESSys/RHESSys/wiki/Worldfile) and [_flowtable_](https://github.com/RHESSys/RHESSys/wiki/Flowtable) input files.

* When running the RHESSysPreprocess function, follow existing instructions, and add the “asprules” argument, with the path to your rules file, e.g.   

      asprules = "worldfiles/asp_rules.txt"    
> (this is setting the argument asprules to find the rules file called asp_rules.txt in the worldfiles directory)    
    (include this argument with all the other RHESSysPreprocessing arguments, i.e. type=X, raster=X, template=X, etc...)    

   
* Include the _**asprules**_ command option in the R **RHESSysPreprocess** command:    

      RHESSysPreprocess(    
      template = template,     
      name = name,     
      type = type,     
      typepars = typepars,     
      streams = streams,     
      overwrite = overwrite,     
      asprules = asprules,     
      skip_hillslope_check = T)    

### Running RHESSys-MSR    
-	Multiscale routing is automatically triggered when the structure of the worldfile & flowtable are formatted for MSR/aspatial patches  (which is generated when the _**asprules**_ command is included when creating the worldfile/flowtable)    
(Note: the -msr command line option is no longer needed to invoke Multi-scale-routing, RHESSys recognizes the MSR worldfile/flowtable structure)     

### Output
-	In addition to existing patchIDs - familyIDs will indicate the overarching families that individual patches belong to.
-	**rz_transfer**, **unsat_transfer**, and **sat_transfer** are new outputs at the patch level that capture the amount being laterally transferred to other patches within the patch family (positive values of gains, negative for loses).

### ASP rules file    

|Variable|Definition|
|--------|----------|
ID| rule identification number    
subpatch_count| the number of patches in the patch family, must occur in the rules doc above the patch level    
_patch| delineates where patch (family) level state variables begin    
pct_family_area| percent of the patch family area made up by EACH constituent aspatial patch;    include a value for each patch separated by the pipe character, all values must sum to 1     
_canopy_strata| delineates where canopy strata level variables begin    
veg_parm_ID| default ID for each vegetation type in each patch    


* An asp_rules file can contain just one rule or multiple Rules    
* Each Rule must have a unique ID        
* Each Rule can have a unique combination of patch counts and vegetation types    
* Patches can be identical or different
* The patch family can be divided into any number of patches       
* The percent area allotted can differ per patch, but all patches within a Patch Family must sum to 100%, i.e.: 2 patches=60/40%, 6 patches=35/25/20/10/5/5%    
* Values for percent family area, canopy strata, and vegetation parameter ID must be delimited by the pipe symbol "|" (vertical line bar) to differentiate each aspatial patch     
* The pct_family_area, canopy_strata, and veg_parm_ID variables must have values for each subpatch_count (i.e. if the subpatch_count is 3, then there must be 3 values included for pct_family_area separated by "|", 3 values for canopy_strata separated by "|", 3 values (or combination of value in the case of multiple strata in a patch) for veg_parm_ID separated by "|"    
* Each patch within a patch family can have one or multiple strata; parameter ID's for multiple strata in the same patch only need to be separated by a space    
* Empty lines, indentation, and white spaces are okay; anything preceded by # will be ignored (so comments can be included)    

![asp_rules_text_file_diagramed](https://github.com/RHESSys/RHESSys/assets/3721146/ab5cd234-3c1f-40de-ba36-43a41137ecb3)

#### Text file of asp_rules as it would appear for use:    

![asp_rules_text_file](https://github.com/RHESSys/RHESSys/assets/3721146/ca5de569-f3b7-44be-9328-b5d219c155f2)

#### Example asp_rules file explained    
This is an asp_rules file with 2 rules:    
  * Rule 1 is for Patch Family's that contain 3 patches: 40% of the patch family consists of conifers & grass, another 40% consists of just shrubs, and 20% is just grass    
  * Rule 2 is for Patch Family's that contain 2 patches: 50% of the patch family consists of shrubs & grass, and 50% consists of just grass    
  * Because there are 2 rules, a [ruleID map](https://github.com/RHESSys/RHESSys/wiki/asp-rules-map) is needed to delineate what areas are defined by the make up of rule 1, and what areas are defined by the make up of rule2 (Simply a watershed map with areas assigned either 1 or 2, to which the respective rule will be applied)       
  * In the case where all patch family's have the same make up - only 1 rule is needed and no map is required    

![asp_rules_figure8](https://github.com/RHESSys/RHESSys/assets/3721146/f0cfa1fc-cb69-4d36-bf54-0ad79d64f5d1)    





