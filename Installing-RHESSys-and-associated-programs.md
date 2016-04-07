**Installing on Mac OS X

Below are instructions for installing the GRASS 6.4 binary, RHESSys, and R on Mac OS X.    
(There may be differences on Linux or a virtual machine, but hopefully the procedures will be the same/similar, or users of these other platforms can find the installation information to aid them. At this time we do not provide support for PC users, as not all RHESSys/GRASS interface programs are PC compatible).    
In order to install certain RHESSys programs (g2w and CF), GRASS libraries and header files must first be installed, therefore, you must first install GRASS.    

##Installing GRASS GIS##
Frameworks of various Unix image format and GIS libraries are the base requirements for GRASS on Mac OS X. GRASS requires that the frameworks packages be installed prior to installation of GRASS.    
(At this time, g2w works with GRASS 6.4. Please use GRASS 6.4 until updates are made for compatibility with GRASS 7.0)    
You can find the link to download the frameworks packages for Mac OS X at: https://grass.osgeo.org/download/software/mac-osx/    
After installing the frameworks packages, install the GRASS 6.4 binary. You can find the link to download GRASS at:  https://grass.osgeo.org/download/software/mac-osx/    
You can download GRASS for other platforms at: http://grass.fbk.eu/download/software.php (unknown if these downloads include the frameworks packages.) You may want to look here for additional assistance: http://grass.fbk.eu/grass64/source/REQUIREMENTS.html

##Locating GRASS GISBASE##
OS X    
Some RHESSys programs will look for certain GRASS libraries and headers. You must set some environmental variables by pointing the GISBASE to where the libraries and headers are installed. On Mac OS X this should be /Applications/GRASS-6.4.app/Contents/MacOS (assuming you downloaded GRASS version 6.4; if you download a different version, then edit the command for the version you installed).    
If you are running GRASS from the applications folder (default), your GISBASE will be /Applications/<GRASS application name>/Contents/MacOS. For example, if your GRASS application is named GRASS-6.4, you would type the command (Open a terminal window, and at the terminal window command prompt, type) :

$> export GISBASE=/Applications/GRASS-6.4.app/Contents/MacOS

(Recommend including the above command in your .bash_profile file in your users directory)    
If you are working on a platform other than Mac OS X, then point the GISBASE to wherever the GRASS libraries and headers are located.

##Local Installation of RHESSys##
These are instructions for installing RHESSys programs **locally** on a machine. (If you wish to install globally (i.e. executables to reside in /usr/local/bin directory), you will need to do so as root.)    
For local installation, I recommend creating a directory where you will store the executable files (i.e. you may want to make a RHESSys directory on the hard drive). For example, create a RHESSys directory on the hard drive and create a subdirectory within this RHESSys directory called _bin_. You may also want to put the file(s) downloaded from Github within this RHESSys directory as well.   

* Download the RHESSys code from the GitHub website, either by downloading the zip file or cloning the code.  
The directory will contain the following directories: rhessys (latest version of RHESSys), g2w (the files for Grass2World), cf (Create Flowpaths) and util (which contains files for special GRASS interface programs, and FIRE spread model programs).    

* In a terminal window, navigate to the directory where you downloaded the code from GitHub.    
Go into each of the subdirectories to compile the programs individually.        
(Only use the makefile at the main directory level if you are doing a global installation (as root).    
Go into each subdirectory (i.e. rhessys, g2w, cf) and type _make_ at the terminal window command prompt (command to change directories = cd):    

$> cd rhessys    
$> make    
This will create an executable called rhessysX.XX   

Go into each of the following subdirectories and type make at the terminal window command prompt:    
g2w/grass2world (creates the executable g2w)    
g2w/AverageTables_Unix (creates the executable rat)    
cf (creates the executable cfXX.XXX, i.e. cf10.0b3)    

* For organizational purposes, I suggest that you create a new directory to store the executables. I suggest creating a new directory called _bin_ within the RHESSys directory, i.e. /RHESSys/bin. Move the executables from each of the subdirectories into this new ‘bin’ directory (rhessys5.18, g2w, rat, cf10.0b3). However you choose to organize the files, **make sure that the executables g2w and rat are in the same directory**, side by side.    

* As this is a ‘local’ install, each user needs to set some environmental variables that are read and executed when the bash shell (terminal window) is invoked.    
Create or edit an existing text file called **.bash_profile** so that it includes instructions on where the system can find these new executables (rhessys5.18, g2w/rat, cf10.0b3) when you call/try to run them.    
* Create a **.bash_profile** (that is actually dot bash_profile) text file in your user home directory (i.e. /users/your_user_name).    
* In this file, include a pointer to the directory containing the executables by including the **full path** to the directory. For example, if you have organized per my suggestion and put the executables (rhessys5.18, g2w/rat, cf10.0b3) in a directory such as /RHESSys/bin, then include the following lines in the **.bash_profile**:    

export PATH=.:$RHESSYSENV/bin:$PATH:**/RHESSys/bin**    
export RHESSYS_BIN=**/RHESSys/bin**    

once you have created/edited the .bash_profile text file, execute it with the source command:        
$> source .bash_profile    
(To test it -  at the terminal window command prompt, type the RHESSys executable name (i.e. rhessys5.18.r2). If you get the following error:        
FATAL ERROR: Cannot open world file    
then the program is successfully being called by the commands included in the .bash_profile text file, but it will error as no input information (worldfile) has been provided.)

##R Statistical Program##
R is a free software environment for statistical computing and graphics. It compiles and runs on a wide variety of UNIX platforms, Windows and Mac OS X. You can download R at http://www.r-project.org/    
Choose the preferred CRAN mirror, download and install.    
You will need to add a particular R package that handles dates and times. To add this package, start R, under the menu item Packages & Data - open package installer, click get list - select a CRAN mirror, search for _chron_, when it comes up in the list, highlight _chron_ and click **install selected**. To load the library into the current R workspace, at the R window prompt, type:    
R> library(chron)    

It is useful to create an initialization file that will automatically load any frequently used R packages each time you start a new R session (RHESSys R package coming soon!). Create a **.Rprofile** (that is dot Rprofile) text file in your user home directory (i.e. /users/your_user_name), and include the command to load a package:    
load(chron)    

Each time you start R, it will then automatically load the _chron_ package. Later, once the RHESSys package is ready, you can include the command to automatically load it as well.


##Global Building of RHESSys##
The RHESSys source tree contains three separate tools: RHESSys, CF (create flowpaths), and g2w (GrassToWorld). Note that default values are specified in the makefiles. This means if you choose to override them you must specify the -e option when running make.    
As a convenience there is a makefile at the main source tree that will build and install all RHESSys programs in a global install (this will require root access to the machine - see above for instructions on how to install locally). Before running that file, make sure that you have set all necessary environment variables as listed below.
    
**rhessys**    
Dependencies: None    
Build Instructions: from the RHESSys directory containing the makefile:    
$> make; make install    

_Environmental Variables_   

Name|Description|Default
---------|---------|----------    
RHESSYS_BIN|	 The path of the RHESSys installation location|	 /usr/local/bin
PGM|	Name of the RHESSys binary prodouced|	rhessys<version>
CC|	C Compiler to use|	gcc

**cf**    
Dependencies: GRASS version 6.x    
Build Instructions:     
$> make; make install    

_Environmental Variables_ 
   
Name|	Description|	Default    
------|---------|--------    
RHESSYS_BIN|	 The path of the RHESSys installation location|	 /usr/local/bin    
PGM|	 Name of the create flowpaths executable|	 cf    
GISBASE|	Base GRASS install|	none. this variable must be set    
CC|	C Compiler to use|	gcc

**g2w**
Dependencies:GRASS version 6.x    
Build Instructions:    
$> make; make install    

_Environmental Variables_    

Name|	Description|	Default
RHESSYS_BIN|	 The path of the RHESSys installation location|	 /usr/local/bin
PGM|	 Name of the grass2world executable|	 g2w
GISBASE|	Base GRASS install|	none, this variable must be set
CC|	C Compiler to use|	gcc