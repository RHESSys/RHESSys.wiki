

This outlines the steps to get RHESSys to compile and run on a windows system by using the Windows Subsystem for Linux (WSL) along with RHESSysIOin. This essentially allows you to run a native Linux installation via Bash on the Windows operating system. There instructions are similar but not the exact same as how to run on a native linux installation or on a linux server.

Requirements:
- Windows 10
- Administrator privileges

Installing WSL and required libraries
1)	Enable the WSL (also available, and potentially more up-to-date, from official WSL documentation online: https://docs.microsoft.com/en-us/windows/wsl/install-win10 )
a.	Open PowerShell as Administrator
b.	Run: 
Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
c.	Restart computer when prompted
2)	Install a Linux distribution – in this case Ubuntu
a.	Search for Ubuntu in the Windows Store (just plain/current “Ubuntu” should be fine, not the long-term releases with the version numbers)
b.	Choose “Install” from the store page, and follow prompts
3)	Initialize Ubuntu
a.	Open Ubuntu for the first time – start menu entry for “Ubuntu” will open a new bash
b.	Follow prompts and create a username and password – this does not have to match your windows username and password.
4)	Update, upgrade, and get new packages
a.	First update and then upgrade the existing packages with the following command:
sudo apt update && sudo apt upgrade
b.	Get the build-essential package, which includes GCC, needed to compile RHESSys. Run: sudo apt-get install build-essential
c.	New versions of rhessys using output filters (develop Jan 2021) may not compile using GCC and may need additional packages. The following libraries may/will be needed: clang, libbsd-dev, libnetcdf-dev
d.	If you are using RHESSys-Fire (Develop branch Jan 2019), OpenMP parallelization, NetCDF inputs, or other non-standard functionality see the packages below, and use the same “sudo apt-get install” preface along with the package name to install (this list may not be comprehensive).
i.	libboost-all-dev (Boost library for RHESSys-Fire)
ii.	libnetcdf-dev (to allow use of NetCDF input files)
iii.	libevent-dev (Asynchronous event notification, possibly needed for parallelization)
iv.	tmux (allows for multiple terminals from a single screen, for parallelization I think)
v.	libomp-dev (OpenMP parallelization)		
vi.	intel compiler (try these instructions)

Running RHESSys via RHESSysIOinR with WSL

If using the RHESSysIOinR R package, very little will need to be done differently than normal, but the limited differences and points of importance will be listed here along with a brief description of how it works internally.

1)	R, RStudio, and other applications can and will be easier to run NATIVELY on Windows, not through Ubuntu
2)	Files can (and will more easily) be stored on the NATIVE windows file system, e.g. C:\Users\your_name\Documents\my_project
3)	Compiling – 2 options
a.	Compile as usual via a command line ‘make’, but you need to use the ubuntu bash and navigate to your version of rhessys, which if on the native windows file system would look like: ‘cd /mnt/c/Users/your_name/Documents/rhessys’, and you would then run: ‘make’ or if running wmfire, run: ‘make wmfire=’T’ ‘
b.	Use the RHESSysIOinR function compile_rhessys(). Function allows you to point to a local rhessys version, set location for output, automatically remove objects, and add arguments both to the C gcc/clang call as well as the makefile call (eg wmfire=’T’) See the help and argument descriptions  on the compile_rhessys() function for more detailed info.
4)	Running RHESSys via RHESSysIOinR.
a.	RHESSysIOinR will automatically use WSL when it detects a user running Windows. This is done using R’s system() function which sends commands to the Windows cmd prompt, which then by using ‘bash’ or ‘wsl’ open WSL/send commands to WSL.
b.	Paths are corrected automatically where needed, so all commands within WSL are correctly pointing to the Windows files being used (note: this direction of file access is just fine, there can be issues the other direction, e.g. modifying Linux files from Windows, though I think those are partially solved in WSL2).
c.	
