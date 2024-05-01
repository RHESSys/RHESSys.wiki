<a name="top"></a>

* [RHESSys Install on Mac OS X](#local-installation-of-rhessys)           
    * After Mac OS X update    
* [R/Rstudio](#r-statistical-program)
* [RHESSys Install on Linux](#linux)    
* [RHESSys on Windows](https://github.com/RHESSys/RHESSys/wiki/RHESSys-on-Windows)    

Old Methods
* [GRASS](#installing-grass-gis)

Below are instructions for installing RHESSys and R/Rstudio on Mac OS X.    
(There may be differences on Linux or between different versions of Linux. Hopefully the procedures will be the same/similar, or users of other platforms can find the necessary installation information to aid them.    
At this time we do not provide support for PC users. PC users - recommend installing a virtual machine with a Linux operating system on it, i.e. Virtual Box with Ubuntu operating system).    
    

[Back to the top](#top)

## Local Installation of RHESSys    

These are instructions for installing RHESSys programs **locally** on a machine (recommended). (If you wish to install globally - not recommended [i.e. executables to reside in /usr/local/bin directory], you will need to do so as root.)    
For local installation, I recommend creating a directory where you will store the executable files (i.e. you may want to make a RHESSys directory on the hard drive). For example, create a RHESSys directory on the hard drive and create a subdirectory within this RHESSys directory called _bin_. You may also want to put the file(s) downloaded from Github within this RHESSys directory as well. For example:   

    /RHESSys    
    /RHESSys/bin    
    /RHESSys/rhessys_git (directory rhessys_git created when code is downloaded)   


* Download the RHESSys code from the GitHub website, either by downloading the zip file or cloning the code.  
The directory will contain the following directories:    
**_Master Branch_**    
rhessys (latest version of stable code)     
util (contains files for the FIRE spread model, special GRASS interface programs, and additional operational tools)    
g2w (files for Grass2World - the old method of generating a worldfile)    
cf (files for Create Flowpaths - the old method of generating a flowtable)    
**_Develop Branch_**    
rhessys (latest version of code in development).    
FIRE (files for FIRE spread model).    
util (special GRASS interface programs, and additional operational tools)
    

* In a terminal window, navigate to the directory where you downloaded the code from GitHub (i.e. rhessys_git).    
Within the subdirectory _rhessys_, use the **makefile** to compile the RHESSys executable.           
$> cd rhessys_git    
$> cd rhessys    
$> make    
This will create an executable called rhessysX.XX     

* For organizational purposes, we suggest that you create a new directory to store any executables. We suggest creating a new directory called _bin_ within a main RHESSys directory, i.e. /RHESSys/bin. Move any compiled executables into this new ‘bin’ directory.     
(Required for older method - this would include the rhessysX.XX, g2w, rat, and cf10.0b3 executables. For users still operating with these older methods, however you choose to organize the files, **make sure that the executables g2w and rat are in the same directory**, side by side.)    

* With this type of ‘local’ install, each user may want to set some environmental variables that are read and executed when the bash shell (terminal window) is invoked.    
To do this - create or edit an existing text file within the users home directory called **.bash_profile** so that it includes instructions on where the system can find the rhessys executable when it is called/when rhessys is attempted to be run. (If you choose not to set this up - then you will need to include the full path to the rhessys executable location on the rhessys command line).       
* Create a **.bash_profile** (that is actually _dot bash_profile_) text file in your user home directory (i.e. /users/your_user_name/.bash_profile).    
* In this file, include a pointer to the directory containing the rhessys executable by including the **full path** to the directory. For example, if you have organized per these suggestions and put the executable in a directory such as /RHESSys/bin, then include the following lines in the **.bash_profile**:    

export PATH=.:$RHESSYSENV/bin:$PATH:**/RHESSys/bin**    
export RHESSYS_BIN=**/RHESSys/bin**    

once you have created/edited the .bash_profile text file, execute it with the source command:        
$> source .bash_profile    
(To test it -  at the terminal window command prompt, type the RHESSys executable name (i.e. rhessysX.XX). If you get the following error:        
FATAL ERROR: Cannot open world file    
then the program is successfully being called by the commands included in the .bash_profile text file, but it will error as no input information (worldfile) has been provided.)

[Back to the top](#top)

## R Statistical Program
R is a free software environment for statistical computing and graphics. It compiles and runs on a wide variety of UNIX platforms, Windows and Mac OS X. You can download R at    
http://www.r-project.org/    
Choose the preferred CRAN mirror, download and install.    
You will also want to install Rstudio - an integrated development environment for R (dependency - Rstudio requires that R is installed, so install R first). You can download RStudio at https://www.rstudio.com/ 

You will need to add the R package **_chron_** that handles dates and times. To add this package, start R (or RStudio), under the menu item Packages & Data - open package installer, click get list - select a CRAN mirror, search for _chron_, when it comes up in the list, highlight _chron_ and click **install selected**. To load the library into the current R workspace, at the R window prompt, type:    
R> library(chron)    

[Back to the top](#top)

# Linux    
**(Mint/Ubuntu)**   

Written by Tung Nguyen - WSU    
Spring 2014    

Note: This guide is written for laptop/PCs running on Linux Mint 16 KDE 64-bit (Ubuntu-based) but it might work for other Linux distros as well!    

1.	Important: Install both GRASS & GRASS-dev so that both GRASS headers and libraries will be installed
Linux Mint (Ubuntu) users can get GRASS from this link https://launchpad.net/~ubuntugis
Other Linux distros can find their corresponding GRASS-GIS versions from here http://grass.osgeo.org/download/software/linux/    
➢	Open your terminal (Ctrl + Alt + T) and add this PPA to your system    
$> sudo add-apt-repository ppa:ubuntugis/ubuntugis-unstable    
➢	Then install GRASS & GRASS-dev    
$> sudo apt-get update    
$> sudo apt-get install grass    
$> sudo apt-get install grass-dev

2.	Set GRASS GISBASE path
This step will make sure some RHESSys programs know where GRASS libraries and headers are
 
➢	Create a .bash_profile file (note the “.” before the actual filename) in your home folder using your favourite text editor (emacs, vi, gedit, etc). This file will be loaded when you first log-in to your Linux system. For example:    
$> emacs ~/.bash_profile    
➢	Copy and paste the following lines to your .bash_profile file. Save changes and exit emacs (Ctrl + x + s and then Ctrl + x + c)    

!/bin/bash    

CRM .bash_profile    

echo "Loading ${HOME}/.bash_profile"    
source ~/.profile # get the paths    
source ~/.bashrc  # get aliases    

end of ~/.bash_profile    

➢	Create a .profile file in your home folder using a text editor. This file will be sourced by the .bash_profile file and makes every PATH & Environment variables in it available each time you log-in to your system. For example:    
$> emacs ~/.profile    
➢	Copy and paste the following lines to your .profile file. Note that the location of your installed GRASS might be different so double check to make sure you get the path correct. In my .profile file, I also create paths so that I can run RHESSys and other RHESSys-related programs from the terminal    

 ~/.profile: executed by the command interpreter for login shells.    
 This file is not read by bash(1), if ~/.bash_profile or ~/.bash_login exists.    
 see /usr/share/doc/bash/examples/startup-files for examples.    
 the files are located in the bash-doc package.    


 BASE - PATH                                         

export GISBASE=/usr/lib/grass64    
export PATH=.:$RHESSYSENV/bin:$PATH:~/RHESSys/bin    
export RHESSYS_BIN=~/RHESSys/bin    

3.	Download RHESSys    

➢	Create a RHESSys folder in your home folder (using mkdir command) and then create a bin folder inside that RHESSys folder. Download latest version of RHESSys from here    
https://github.com/RHESSys/RHESSys/archive/master.zip    
➢	Extract that zip file inside your RHESSys folder. You should have cf, g2w, rhessys & util folders after this step    

4.	Compile RHESSys & related programs    
a)	Compile RHESSys     
•	Go to rhessys folder    
$> cd rhessys/    
•	Make change to the makefile so that after finishing compiling it will copy the executable file e.g. rhessys5.18.rXXX to ~/RHESSys/bin folder    
$> emacs makefile    
•	Replace /usr/local/bin with the correct path ~/RHESSys/bin. Save changes and exit    
•	In your terminal, type    
$> make; make install    
•	Check if you have RHESSys executable file in your ~/RHESSys/bin folder    
b)	Compile g2w file in grass2world folder    
•	Change to g2w folder and then grass2world    
•	Make similar change to the makefile as you did in previous step: replace /usr/local/bin with the correct path ~/RHESSys/bin. Save changes and exit    
•	In your terminal, type    
$> make; make install    
c)	Compile rat file in AverageTables_Unix folder    
•	Switch to AverageTables_Unix folder     
•	Make similar change to the makefile as you did before: replace /usr/local/bin with the correct path ~/RHESSys/bin    
•	For some reasons, Linux machines cannot find the path to GRASS libgrass_datetime.6.4.3.so. Thus, we have to explicitly specify that in the makefile    
o	Add this line to your makefile:    
GISDATE = -lgrass_datetime    
o	Go to line #12, add the newly created variable to the compile line. The line should look like this after editing    
$(PGM): $(OBJECTS)    
	$(CC) $(CFLAGS) $(OBJECTS) -L$(GISBASE)/lib -o $(PGM) $(GISLIB) $(GISDATE) $(XDRLIB) -lm    
o	Save changes and exit    
•	In your terminal, type    
$> make; make install    
•	You will get the rat executable file with many warnings but that’s ok!    
d)	Compile cf file in cf folder    
•	Switch to cf folder     
•	To compile cf, you need libbsd-dev package installed    
$> sudo apt-get install libbsd-dev    
•	Make similar change to the makefile as you did before: replace /usr/local/bin with the correct path ~/RHESSys/bin    
•	We also have to make changes to the makefile because of the same reason mentioned above. Copy these two lines and replace corresponding lines (#8 & #9) in the makefile    
LDLIBS = -L$(GISBASE)/lib -lgrass_gis -lgrass_datetime -lm     
LDLIBS_TESTS = `pkg-config --libs glib-2.0` -L$(GISBASE)/lib -lgrass_gis -lgrass_datetime -lm    
•	Save changes and exit    
•	In your terminal, type    
$> make; make install    
•	Again, you will get the cf10.xxx executable file with many warnings!    
➢	Compile cst, cxy and lairead files in util folder    
•	Switch to util folder and then subsequent subfolders: cst, cxy & lairead    
•	Make similar changes to the makefile as we already did when compiling rat file in AverageTables_Unix folder    
•	In your terminal, type    
$> make; make install    
➢	Check your bin folder to make sure you have all necessary executable files: rhessys5.18.xxx, g2w, rat, cf10.xxx & lairead    

5.	Enjoy your RHESSys!!!    


[Back to the top](#top)

##Global Building of RHESSys##
**Must be done as root. See above for local install** 
   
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
[Back to the top](#top)


Old Methods:    
In order to install certain RHESSys programs (g2w and CF), GRASS libraries and header files must first be installed, therefore, you must first install GRASS.    

## Installing GRASS GIS
Frameworks of various Unix image format and GIS libraries are the base requirements for GRASS on Mac OS X. GRASS requires that the frameworks packages be installed prior to installation of GRASS.    
    
You can find the link to download the frameworks packages for Mac OS X at: https://grass.osgeo.org/download/software/mac-osx/    
After installing the frameworks packages, install the GRASS 6.4 binary. You can find the link to download GRASS at:  https://grass.osgeo.org/download/software/mac-osx/    
You can download GRASS for other platforms at: http://grass.fbk.eu/download/software.php (unknown if these downloads include the frameworks packages.) You may want to look here for additional assistance: http://grass.fbk.eu/grass64/source/REQUIREMENTS.html

### _Locating GRASS GISBASE_
OS X    
Some RHESSys programs will look for certain GRASS libraries and headers. You must set some environmental variables by pointing the GISBASE to where the libraries and headers are installed. On Mac OS X this should be /Applications/GRASS-6.4.app/Contents/MacOS (assuming you downloaded GRASS version 6.4; if you download a different version, then edit the command for the version you installed).    
If you are running GRASS from the applications folder (default), your GISBASE will be /Applications/<GRASS application name>/Contents/MacOS. For example, if your GRASS application is named GRASS-6.4, you would type the command (Open a terminal window, and at the terminal window command prompt, type) :

$> export GISBASE=/Applications/GRASS-6.4.app/Contents/MacOS

(Recommend including the above command in your .bash_profile file in your users directory)    
If you are working on a platform other than Mac OS X, then point the GISBASE to wherever the GRASS libraries and headers are located.    

To install the RHESSys/GRASS interface programs:    
Go into each of the following subdirectories and type make at the terminal window command prompt:    
g2w/grass2world (creates the executable g2w)    
g2w/AverageTables_Unix (creates the executable rat)    
cf (creates the executable cfXX.XXX, i.e. cf10.0b3)  

## R/Rstudio Notes    
It is useful to create an initialization file that will automatically load any frequently used R packages each time you start a new R session (RHESSys R package coming soon!). Create a **.Rprofile** (that is dot Rprofile) text file in your user home directory (i.e. /users/your_user_name), and include the command to load a package:    
load(chron)    

Each time you start R, it will then automatically load the _chron_ package. Later, once the RHESSys package is ready, you can include the command to automatically load it as well.