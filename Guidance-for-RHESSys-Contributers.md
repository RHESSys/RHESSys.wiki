  
Adding functions
See existing IOin_XXXX functions, run_rhessys_single, or run_rhessys_multi to see the expected data structure for each type of input, Most use named lists.
inputs to run_rhessys_multi should explicitly contain all of the numeric/text inputs for each scenario. E.g. you would input 'c(1, 2, 3, 4, 5)' NOT c(1:5), this is more realistic when dealing with distributions - you would use the output of runif(), not the inputs to the function.
Documentation
Any functions should have input/output expectations clearly stated, at the top of the function in comments or in the roxygen documentation, potentially add a trello card if needed.
Package + function structure
This is approximate structure/workflow of the RHESSysIOinR package

A. Input/scenario generation

IOin_XXXX (rhessys, tec, header, def_pars, std_pars, etc)
Different outputs for various types of scenario generation, potentially using wrappers around other IOin_ functions
Passed as args to run_rhessys_single or run_rhessys_multi
B. Scenario iteration - run_rhessys_multi

run_rhessys_multi to parse inputs with multiple scenarios
This may be messy with multiple inputs varying over scenarios - currently using multiplicative combination, can add different rules in future for scenario combination.
Wrapper around run_rhessys_single
C. Assemble RHESSys run and write files - run_rhessys_single

writes files and combines text inputs as is appropriate for a single run, and then calls RHESSys
Currently set up to handle and write if needed: header, def, clim basestation, output filter files.
Complex file generation like sampling climate or writing redefines might make more sense to do outside of this function. Guiding logic is processing time, if large do outside of run_rhessys_single
D. Handle/select output

Multiple functions to read, edit, create output filters, which can then be written on the fly in run_rhessys_single
Legacy options: output_control() called within run_rhessys_single allows for multiple types of subsetting of traditional (unfiltered) rhessys output.