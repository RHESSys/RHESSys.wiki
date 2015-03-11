RHESSys output variables can be viewed spatially in GRASS by replacing raster map ID numbers with values for a particular output variable. This requires using a map that has multiple ID’s so that spatial variation exists, such as the hillslope or patch maps. For instance, you wouldn’t use the basin map as it only has a single ID of 1; therefore, there is no spatial variation. You match the spatial aggregation of generated RHESSys output (i.e. patch output) to the map used to define that spatial level (i.e. the patch map). 

For example, to display monthly patch output, first you must extract the data you are interested in viewing spatially from the patch.monthly RHESSys output file, and convert it to a format that can be read into GRASS (it needs the patch ID and values for the variable you want to view spatially). You can use a command language called AWK to extract the data in the correct format. AWK is a programming language designed to search for and match patterns, and allows you to manipulate files containing columns of data and strings. AWK is very useful for general operation of UNIX commands and for reducing data files, and comes with all UNIX operating systems. For information on AWK, see the on-line help and information pages (you may also want to look at a similar UNIX command called SED).

AWK can be run from a single command line at the UNIX prompt. For example, following is an AWK command line script to extract data from a RHESSys patch.monthly output file :

(($1 == mth)&&($2==year)){printf("\n%d:%d:%f",$6,$6,$col)}

Write this command line into a text file, call it extmonth.awk. This will extract the patch ID (column 6), and the user supplied info for the month, year, and column of interest.

You must decide what variable you want to look at spatially, and what the column number of that data is in the output file. (A list of output headings is available on the RHESSys website, or read the output into a program such as R to see the output columns). For example, in the Patch Monthly Output File Column Contents, average monthly LAI is in column 14. 

Now you can use the AWK program to extract the LAI column in the format necessary to be read into GRASS. AWK is a pattern matching program, so you must give this AWK command some conditional information so it is able to extract what you want from patch.monthly file. Spatial output is only viewed for a single temporal period, i.e. one day or one month. So you need to know what time period of data your output file contains. 

Move into the directory where your output resides (i.e. the out directory). Run the AWK script file extmonth.awk, supply the command line with the month/year of the data you want to extract, and the column number for the variable you want to extract (i.e. column 14 for LAI):    

U> awk –f extmonth.awk mth=8 year=2005 col=14 < example_patch.monthly > Aug05.lai    
 
This will create a text file called Aug05.lai.  
Start GRASS. The GRASS r.recode command is used to map the LAI values to the patch map. Supply the GRASS r.recode command option input= with the name of the map you are recoding the LAI values to, and supply the GRASS r.recode command option output= with the new LAI map you are creating, and after the < character, provide the text file of values you are inputting. You can assign the new map of LAI any output name you like (the example given below simply indicate to fill in a map name for each scenario.)

G> r.recode input=patch_map output=new_map < text_file_of_extracted_date  
i.e.  
G> r.recode input=w8dem.cl output=Aug05LAI < Aug05.lai 

Display the map:    
G> d.rast new_map_name (a map you just created with r.recode)    






Examples 1)    
Display the Gamma value at patch level    
This manual is to display the distribution of Gamma values at the watershed level and spatial distribution of Gamma at the patch level. First of all, use the awk program to read the patch number and Gamma value at the patch level   
Content of text file called gamma.awk:    
{a = 0;} ($11>0) {printf("%f %f\n",$1,$10); a=1;}

Type the following command to invoke the awk script:    
U> awk -f gamma.awk <flow.test> test.gama    

You can create the text file only including patch number and Gamma value.    
Then, you use R program to read 'test.gamma' text file:
R> testg = read.table("../flowtables/test.gamma",header=F)    
R> test_gama=sprintf("%d:%d:%f",testg$V1,testg$V1,testg$V2);    
R> write.table(test_gama,file="../flowtables/test.gamma.txt",row.names=F,col.names=F,quote=F);    

To display the spatial distribution of Gamma at the patch level, you bring the 'b201.gamma.txt' into the grass program by using 'r.recode' command:    
G> r.recode input=patch.cl output=test.gama<test.gama.txt

To plot the distribution of Gamma at the watershed level, you use the R program.    
R> hist(testg$V2,main="Test watershed")