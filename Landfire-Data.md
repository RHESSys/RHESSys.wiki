## Downloading data from the LANDFIRE Data Distribution Site
(information provided by Ryan Bart)

For the 2016 remap, Landfire no longer generates fire return interval as a separate data layer. Instead, it can be found in the Biophysical Setting (BPS) product. That product caontains 2000+ unique IDs for different regions/ vegetation types/ fire characteristics. The 2014 product does generate a fire return interval.    

To obtain the 2014 product - go to the [LANDFIRE](https://www.landfire.gov/) Data Distribution Site    
(from LANDFIRE site, go to "Get data" and click Data Distribution Site).    
Click on the little map to get to full map viewer.    
Select the download tool.    
In the Download tool details (menu on left), select 'LF 2014 (LF_140)', then under that selext Fire Regime, then click on us_140 Mean Fire Return Interval.    
From the menu on the right, expand the Data Download Tool menu option, Click the method box, choose Download Area by Template, then select State Boundaries from template dropdown menu.    
Click on full map viewer within area of interest (i.e. California). This will take you to a new [USGS website (example)](https://landfire.cr.usgs.gov/Website/distreq/RequestSummary.jsp?TID=AT02&ID=1900&IDDESC=California&PL=FB608HZ)       
Area of interest (California) is split into east and west. Click modify and change download to tif with attributes and projection to UTM.    
Finally, download that data.    

Landfire Fire Return Interval (fri) Table    
ℹ️ Deciphering the table - example: A map value of 10 means that area has a fire return interval of 46 - 50 years, or a 50 year FRI    

fri_map_value | fri_description | fri_description_short    
----------|-----------------|----------------------|    
1| 0-5 Years| 5 
2| 6-10 Years| 10
3| 11-15 Years| 15
4| 16-20 Years| 20
5| 21-25 Years| 25
6| 26-30 Years| 30
7| 31-35 Years| 35
8| 36-40 Years| 40
9| 41-45 Years| 45
10| 46-50 Years| 50
11| 51-60 Years| 60
12| 61-70 Years| 70
13| 71-80 Years| 80
14| 81-90 Years| 90
15| 91-100 Years| 100 
16| 101-125 Years| 125 
17| 126-150 Years| 150 
18| 151-200 Years| 200 
19| 201-300 Years| 300 
20| 301-500 Years| 500 
21| 501-1000 Years| 1000
22| >1000 Years| 2000
111| Water| NA
112| Snow/Ice| NA
131| Barren| NA
132| Sparsely Vegetated| NA
133| Indeterminate Fire Regime Characteristics| NA