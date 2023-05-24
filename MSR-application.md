Multi-Scale Routing Setup    
Author: Will Burke    
Date: Fall 2019    

1. [How it works](https://github.com/RHESSys/RHESSys/wiki/MultiScale-Routing)    
1. [Set Up](#set-up)    
1. [Generate MSR input files](#generate-msr-input-files)    
1. [Running RHESSys-MSR](#running-rhessys-msr)    
1. [Output](#output)    
1. [ASP rules file contents](#asp-rules-file-contents)    

### Set Up    
-	Download and use the [RHESSysPreprocessing R package](https://github.com/RHESSys/RHESSysPreprocessing) to setup the [_worldfile_](https://github.com/RHESSys/RHESSys/wiki/Worldfile) and [_flowtable_](https://github.com/RHESSys/RHESSys/wiki/Flowtable) input files.    
-	Begin setup normally with a [template](https://github.com/RHESSys/RHESSys/wiki/Template) and associated input maps. Example templates are included with the RHESSys develop branch code download, in the util/templates/Standard directory, for both [standard](https://github.com/RHESSys/RHESSys/blob/develop/util/templates/Standard/template.new_tags) and [MSR](https://github.com/RHESSys/RHESSys/blob/develop/util/templates/Standard/template.msr) setups (the MSR example is set up for an overstory and an understory, i.e. two stratum, and uses an asp_rule map). 
-	Setup/modify/write your rules file. The “rules file” is needed for multiscale routing, and it defines the setups of patch families and patches within them. A rule ID will at minimum have the information on the number of patches in the patch family (subpatch_count), and the percent coverage of each of the constituent patches (pct_family_area). Additional information, to overwrite any information included in the template can be included specifically for each patch, and basics such as the cover type should probably be included with any use of multiscale routing. See [term definitions](#asp-rules-file-contents) and [example rules file](https://github.com/RHESSys/RHESSys/blob/develop/util/Multiscale/Example.rules). Example rules file is included with the RHESSys develop code download in the util/Multiscale directory.
-	In the worldfile template, add a patch level state variable called “asp_rule” (insert before the state variable **lna**) and have it point to the input map or value being used to define your patch family rules. In this way either a single patch family rule, or multiple patch family rules for spatial variation can be used. Example:     

>    asp_rule    mode    rule_map    
     or   
     asp_rule    value    1.0    

-	When running the RHESSysPreprocess function, follow existing instructions, and add the “asprules” argument, with it set to your rules file, e.g.   
>   asprules = "worldfiles/asp_rules"    
(this is setting the argument asprules to find the rules file called asp_rules in the worldfiles directory)    
    (include this with all the other arguments, i.e. type=X, raster=X, template=X)    

### Generate MSR input files    
Include the asprules command option in the RHESSysPreprocess command:    

>   RHESSysPreprocess(    
  template = template,     
  name = name,     
  type = type,     
  typepars = typepars,     
  streams = streams,     
  overwrite = overwrite,     
  **asprules = asprules**,     
  skip_hillslope_check = T)    

### Running RHESSys-MSR    
-	Multiscale routing is automatically triggered by the MSR worldfile & flowtable patch family structure (generated when asp_rules are used in creating the worldfile/flowtable) 

### Output
-	In addition to existing patchIDs - familyIDs will indicate the overarching families that individual patches belong to.
-	Rz_transfer, unsat_transfer, and sat_transfer are new outputs at the patch level that capture the amount being laterally transferred to other patches within the patch family (positive values of gains, negative for loses).

### ASP rules file contents    

|Variable|Definition|
|--------|----------|
ID| rule identification number    
subpatch_count| the number of patches in the patch family, must occur in the rules doc above the patch level    
_patch| delineates where patch (family) level state variables begin    
pct_family_area| percent of the patch family area made up by EACH constituent patch; include a value for each patch separated by "|" (pipe character), all values must sum to 1     
_canopy_strata| delineates where canopy strata level variables begin    
veg_parm_ID| default ID for each vegetation type in each patch



