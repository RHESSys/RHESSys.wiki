RHESSys output variables can be viewed spatially in GRASS by replacing raster map ID numbers with values for a particular output variable. 

This requires using a map that has multiple ID’s so that spatial variation exists, such as the hillslope or patch maps. For instance, you wouldn’t use the basin map as it only has a single ID of 1; therefore, there is no spatial variation. You match the spatial aggregation of generated RHESSys output (i.e. patch output) to the map used to define that spatial level (i.e. the patch map). 

For example, to display daily patch output (i.e. _output_patch.daily_), first you must extract the data you are interested in viewing spatially from the _patch.daily_ RHESSys output file, and convert it to a format that can be read into GRASS (GRASS needs the raster map patchID's and values for the RHESSys output variable that you want to view spatially). This format essentially tells GRASS to replace a particular raster map ID with the value for a variable, i.e. replace patchID 23 with a LAI value of 8.2.  You can use a command language called AWK to extract the data and put it in the correct format to read into GRASS.    

AWK is a programming language designed to search for and match patterns, and allows you to manipulate files containing columns of data and strings. AWK is very useful for general operation of UNIX commands and for reducing data files, and comes with all UNIX operating systems. For information on AWK, see the on-line help and information pages (you may also want to look at a similar UNIX command called SED). AWK can be run from a single command line at the UNIX prompt, or commands can be executed from a file. 
___
Note: keeping with the established convention of these notes:  
+ U> indicates a command executed on the terminal window command line  
+ G> indicates a command executed in GRASS GIS  
+ R> indicates a command executed in the R statistical program  
___
### 1) Visualize a RHESSys variable taken directly from the RHESSys output file:

If you just want to take a single output variable straight from a RHESSys output file as it is (i.e. LAI) and visualize it spatially (i.e. patch level output), you can use an AWK script that formats the data as necessary to read into GRASS. Write the following AWK command line in a file, and save it with the file name extdaily.awk:

    (($1 == day) && ($2 == mth) && ($3 == year)) {printf("\n%d:%d:%f",$7,$7,$col)}
 
At the shell prompt, execute the AWK file as follows:
  
    U> awk -f extdaily.awk  col=X  day=X  mth=X  year=XXXX < filename_patch.daily > outputfilename.txt  
 
Where _col_ is the column number you want to extract from the RHESSys patch output file; give the _day_, _month_, and _year_ of the time period you want to extract, give the name of the RHESSys patch output file you want to extract the variable from between the < > symbols, and give the resulting text output file a name - this is the file you will read into grass. 

For example: where LAI is column 14 in the RHESSys output file example_patch.daily:

    U> awk -f extdaily.awk col=14 day=15 mth=8 year=2000 < example_patch.daily > aug_lai.txt

 
## Visualize RHESSys output spatially:
 
Start GRASS. To recode a GRASS raster map with the extracted values:

    G> r.recode input=name_of_raster_map output=new_map_name < text_file_of_variable_to_visualize.txt

Example:   
 
    G> r.recode input=dem30m.cl output=aug_lai < aug_lai.txt  

where:     
+ _dem30m.cl_ is the name of the patch map used to define the patch level of the spatial hierarchy in the worldfile that was used in the simulation that produced the RHESSys output results from which the LAI values were extracted    
+ _aug_lai_ will be the name of the new raster map you are creating    
+ _aug_lai.txt_ is the text file created from extracting the values from the RHESSys output file

____
 
  
### 2) Perform calculations on RHESSys output variables before visualizing spatially:

If you have calculations that you want to do on the RHESSys output data first (i.e. calculate _ET_ by adding _evap_ and _trans_, or do some other sort of aggregation, etc...), bring the RHESSys output into R with the R command ```read.table```, ie:    
````R> pd.w8 = read.table("w8_patch.daily", header=T)````
 
(where _pd.w8_ is the new user defined R object being created (_pd_ indicates patch daily output, _w8_ represents the watershed the output was produced for), and _w8_patch.daily_ is the RHESSys output file)

Perform whatever calculations you need and/or create the new variables. For example, create the new variable ET:    
```R> pd.w8$ET = pd.w8$evap + pd.w8$trans```

Then extract and write the data you want to visualize spatially to a text file. Format the data as needed by GRASS with ```r.recode```, and write the formatted data to a text file to be read into GRASS with ```write.table```:

    R> newRobject = sprintf("%d:%d:%f", Robject$column_for_ID,Robject$column_for_ID, Robject$variable_column_name)    
    R> write.table(newRobject, file="formatted_output.txt", row.names=F, col.names=F, quote=F)

Example:  

    R> ET = sprintf("%d:%d:%f", pd.w8$patchID, pd.w8$patchID,pd.w8$ET)  
    R> write.table(ET, file="et.txt", row.names=F, col.names=F, quote=F)  

this will: 
1) create a new R object called ET that contains the _patchID_ and _ET_ columns, formatted as needed to read into GRASS, and    
2) write that data to a text file called _et.txt_ in the directory you are currently working in 
 
Then start GRASS and use the ```r.recode``` command as above in option 1 to recode the RHESSys output values onto the patch map.  

___  

___

### Display the Gamma value at patch level    

These instructions can be used to display the distribution of Gamma values at the watershed level and spatial distribution of Gamma at the patch level.    
Use the awk program to extract the patchID and Gamma value at the patch level from the _flowtable_:  

Content of AWK script text file called _gamma.awk_ (write this in a text file and call it _gamma.awk_):    
```{a = 0;} ($11>0) {printf("%f %f\n",$1,$10); a=1;}```

Type the following command to invoke the AWK script and extract the necessary data from the _flowtable_:    
```U> awk -f gamma.awk <flowtable_name> test.gamma```   

Create the GRASS formatted text file including just the necessary patchID and Gamma value.      
Use R program to read in the file of extracted data, format the data for GRASS, and write it out to a text file to be read into GRASS:    
```R> testg = read.table("../flowtables/test.gamma", header=F) ```   
```R> gamma=sprintf("%d:%d:%f",testg$V1,testg$V1,testg$V2);```    
```R> write.table(gamma, file="../flowtables/gamma.txt",row.names=F,col.names=F,quote=F);```    

To plot the distribution of Gamma at the watershed level in R:       
```R> hist(testg$V2,main="Test watershed")```

To display the spatial distribution of Gamma at the patch level in GRASS, you bring the 'gamma.txt' file into the GRASS program using ```r.recode``` command:      
```G> r.recode input=patch_map_name output=gamma <gamma.txt```

