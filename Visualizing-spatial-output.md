RHESSys output variables can be viewed spatially in GRASS by replacing raster map ID numbers with values for a particular output variable. 

This requires using a map that has multiple ID’s so that spatial variation exists, such as the hillslope or patch maps. For instance, you wouldn’t use the basin map as it only has a single ID of 1; therefore, there is no spatial variation. You match the spatial aggregation of generated RHESSys output (i.e. patch output) to the map used to define that spatial level (i.e. the patch map). 

For example, to display daily patch output, first you must extract the data you are interested in viewing spatially from the patch.daily RHESSys output file, and convert it to a format that can be read into GRASS (it needs the patch ID and values for the variable you want to view spatially). You can use a command language called AWK to extract the data in the correct format. AWK is a programming language designed to search for and match patterns, and allows you to manipulate files containing columns of data and strings. AWK is very useful for general operation of UNIX commands and for reducing data files, and comes with all UNIX operating systems. For information on AWK, see the on-line help and information pages (you may also want to look at a similar UNIX command called SED). AWK can be run from a single command line at the UNIX prompt, or commands can be executed from a file. 
___
Note: keeping with the established convention of these notes:  
U> indicates a command executed on the terminal window command line  
G> indicates a command executed in GRASS GIS  
R> indicates a command executed in the R statistical program  
___
**1) Visualize a RHESSys variable taken from the RHESSys output file:**

If you just want to take an output variable straight from the RHESSys output and visualize it spatially (i.e. patch level output), you can use an AWK script that formats the data as necessary to read into GRASS. Write the following AWK command line in a file, and save it with the file name extdaily.awk:

    (($1 == day) && ($2 == mth) && ($3 == year)) {printf("\n%d:%d:%f",$7,$7,$col)}
 
At the shell prompt, execute the AWK file as follows:  
```U> awk -f extdaily.awk  col=X  day=X  mth=X  year=XXXX < filename_patch.daily > outputfilename.txt```  
 
Where _col_ is the column number you want to extract from the RHESSys patch output file; give the _day_, _month_, and _year_ of the time period you want to extract, give the name of the RHESSys patch output file you want to extract the variable from between the < > symbols, and give the resulting text output file a name - this is the file you will read into grass. 

For example: where LAI is column 14 in the RHESSys output file example_patch.daily:

```U> awk -f extdaily.awk col=14 day=15 mth=8 year=2000 < example_patch.daily > aug_lai.txt```

===
 
Start GRASS. To recode a GRASS raster map with the extracted values:

```G> r.recode input=name_of_raster_map output=new_map_name < text_file_of_variable_to_visualize.txt```

Example:    
```G> r.recode input=dem30m.cl output=aug_lai < aug_lai.txt```  

(where: dem30m.cl is the name of the patch map used to define the patch level of the spatial hierarchy in the worldfile that was used in the simulation that produced the output results from which the LAI values were extracted; aug_lai will be the name of the new raster map you are creating; aug_lai.txt is the text file created from extracting the values from the RHESSys output file).

____
 
  
**2) Perform calculations on RHESSys output variables before visualizing spatially:**

If you have calculations that you want to do on the RHESSys output data first (i.e. calculate ET by adding evap and trans, or do some other sort of aggregation, etc...), bring the RHESSys output into R with read.table, ie:

```R> pd.w8 = read.table("w8_patch.daily", header=T)```
 
(where pd.w8 is the new R object being created (_pd_ indicates patch daily output, _w8_ represents the watershed the output was produced for), and _w8_patch.daily_ is the RHESSys output file)

Perform whatever calculations you need and/or create the new variables.  Then extract and write the data you want to visualize spatially to a text file. The following command will format the data in the format necessary to be read into GRASS with ```r.recode```:

```R> newRobject = sprintf("%d:%d:%f", Robject$column_for_ID,Robject$column_for_ID, Robject$variable_column_name)```

Example:  
```R> ET = sprintf("%d:%d:%f", pd.w8$patchID, pd.w8$patchID,pd.w8$lai)```  
```R> write.table(ET, file="et.txt", row.names=F, col.names=F, quote=F)```  

(this will: 1) create a new R object called ET that contains the patch ID and ET columns, formatted as needed to read into GRASS, and 2) write that data to a text file called et.txt in the directory you are currently working in) 
 
Then start GRASS and use the ```r.recode``` command as above in option 1 to recode the RHESSys output values onto the patch map.  

___  

___


This manual is to display the distribution of Gamma values at the watershed level and spatial distribution of Gamma at the patch level. First of all, use the awk program to read the patch number and Gamma value at the patch level  

Examples 1)      
Display the Gamma value at patch level    
  
Content of text file called gamma.awk:    
```{a = 0;} ($11>0) {printf("%f %f\n",$1,$10); a=1;}```

Type the following command to invoke the awk script:    
```U> awk -f gamma.awk <flow.test> test.gama```   

You can create the text file only including patch number and Gamma value.      
Then, you use R program to read 'test.gamma' text file:
```R> testg = read.table("../flowtables/test.gamma",header=F) ```   
```R> test_gama=sprintf("%d:%d:%f",testg$V1,testg$V1,testg$V2);```    
```R> write.table(test_gama,file="../flowtables/test.gamma.txt",row.names=F,col.names=F,quote=F);```    

To display the spatial distribution of Gamma at the patch level, you bring the 'b201.gamma.txt' into the grass program by using 'r.recode' command:      
```G> r.recode input=patch.cl output=test.gama<test.gama.txt```

To plot the distribution of Gamma at the watershed level, you use the R program.       
```R> hist(testg$V2,main="Test watershed")```