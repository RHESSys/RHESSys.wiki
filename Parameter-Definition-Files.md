# Parameter Definition file changes
As of RHESSys5.16, all definition file parameter names will be read by the precise parameter name (as they are defined within RHESSys code), rather than by an expected order. In versions of the code prior to 5.16, RHESSys expects definition file parameter values to be listed in a specific order within the definition files, i.e. in soil def files, the value listed on the first line would correspond to the parameter patch_default_ID, the value listed on the second line would correspond to the parameter theta_psi_curve, etc…, regardless of the accuracy of the parameter name listed after the value. 

In the new versions of RHESSys code, inaccurate/misspelled parameter names will be ignored by RHESSys code, and the default value for that parameter (defined within the code) will automatically be used. For example, the default stratum values within the code are set to an **evergreen (conifer)** vegetation type. So, if you are running your model with _grass_ as the vegetation, but the parameter name in your _grass_ definition file for the direct radiation absorption coefficient is missing or misspelled (i.e. K_apsorbtance rather than the correct spelling/term K_absorptance - as has often found to be the case!), then the conifer tree default value for K_absorptance of 0.80 will be used rather than the 0.65 you want for grass. 

The applicable ‘correction’ script/program must be applied to each definition file (each basin, hillslope, zone, soil, and vegetation (or stratum) def file).  Awk programs/text scripts have been developed to make the process of correcting the parameter names within each of the definition files more efficient. 

_Correct_Defs.tar_ includes scripts to aid in correcting definition file parameter names. These correction scripts will maintain the expected order so the definition files can still be used with versions of the code prior to 5.16, while they will correct inaccurate/misspelled parameter names so the def files can be used with RHESSys5.16 +.



