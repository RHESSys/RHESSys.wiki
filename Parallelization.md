This is intended to run a large watershed in parallel in order to speed up the simulation process - not to be confused with distributing multiple RHESSys runs across different cores.    
only one node, with multiple threads - more threads is better, i.e. up to the number of hillslopes (subbasins) you have.    


To compile with openmp, run:

make openmp=TRUE

This should work if you are compiling with GCC. Some Apple machines use a version of clang that doesn’t support openmp. If that is the case, you will get an error when trying to compile. 

Solution:

1.	Need to install additional compiler (I used homebrew):
	brew install clang-omp

2.	Also make sure xcode command line tools are installed. 
	xcode-select –install

Here you can possibly skip to last step, but if it still doesn’t work, do following steps 

3.	Find header file omp.h (if used homebrew to install, then should be something in cellar/…)
	find / -name omp.h 2>devnull

4.	sym link that library to usrlocalinclude  (this step might not be necessary):
	ln –s pathtofileomp.h /usrlocalincludeomp.h

Add usrlocalinclude to bash profile (EXPORT …) or fish profile (SETX …)

5.	When compiling with openmp tell it to use new compiler
	make openmp=TRUE CC=clang-omp


***








#### Hillslope object    
In regard to the hillslope parallelized version of RHESSys, we use _hillslope_ below in reference to the **_hillslope** level of the spatial hierarchy.    

>⚠️ In the past, standard practice was to use a GIS generated _hillslope_ map (which is just the two side of each sub-basin) to define the **_hillslope** level in the template/worldfile. However, with recent _flowtable_ developments, standard practice will be to use a _sub-basin_ map to define the **_hillslope** level of the spatial hierarchy - in order to solve issues in creating the drainage network within the flowable - and ultimately lead to better hydrologic estimates - and you won't as easily run in to pit filling issues.    
For example: our standard practice in GRASS GIS has been to create both a sub-basin map and hillslope map with r.watershed, i.e.    
grass_gis >r.watershed elevation=dem_map threshold=100 basin=b.t100 half_basin=h.t100    
where basin=b.t100 generates the sub-basin map and half_basin=h.t100 generates the hillslope map.    
We would now use the sub-basin map b.t100 rather than the hillslope map h.t100 to define the _hillslope level.  


To run the hillslope parallelized version of RHESSys (as of the Dec, 2018 Develop branch), you must have a hillslope parallelized flowtable.    
This can be done either by re-generating the flowtable from original inputs (preferred), or converting an existing flowtable with [convert_flowtable.R](https://github.com/RHESSys/RHESSys/wiki/Worldfile#these-functions-convert-the-flowtable).     
Currently (as of 1/14/19) the Develop branch should automatically produce a hilslope parallelized flowtable.    

Generate from original inputs:    
* Setup RHESSysPreprocess.R or CreateFlownet.R as normal (see above instructions and included example R scripts)    
* Set argument "parallel" to TRUE    
* Set "make_stream" argument if desired (default is 4, can be set to any integer, or TRUE)    
	Note: The "make_stream" argument defines the distance from an existing stream that the outlet of a hillslope can be set to be a stream.    

Since all hilslopes must have stream outlets, if a hillslope outlet exists outside of the distance threshold set by "make_stream", an error will occur and indicate the problem hillslope/outlet patch of that hillslope. This typically occurs as an artifact of how watershed analysis is done, and how hillslopes are created, which sometimes results in fragmented or very small/skinny hillslopes.    
		- If you don't care about fragmented hillslopes, set "make_stream" to TRUE, and all hillslope outlets will become stream patches, and will route to the stream correctly.    

Convert from existing:    
	- Use the convert_flowtable.R function and set your existing flowtable as the input.    
	- See above notes on the "make_stream" argument, which functions the same in this case.    

Additional information on each function can be found in the R documentation by using help(RHESSysPreprocess), help(world_gen), help(CreateFlownet) etc.    

If you encounter bugs, let me know wburke@bren.ucsb.edu