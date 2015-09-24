How to set up RHESSys for Linux (Mint/Ubuntu) machines    

Tung Nguyen - WSU    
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
