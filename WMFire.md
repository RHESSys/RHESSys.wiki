### Compiling RHESSys-WMFire    
1. If it does not already exist - add a directory named _**lib**_ to your RHESSys code files. It should be added at the same level as _**rhessys**_ and _**util**_.    
(i.e. if you [cloned the RHESSys code files](https://github.com/RHESSys/RHESSys/wiki/How-to-get-RHESSys#clone-via-github-client) and generated the rhessys_git directory - then the RHESSys code files are within the rhessys_git directory. Navigate to rhessys_git and create the new subdirectory _**lib**_ within rhessys_git.)    
2. See instructions for creating the WMFire library (libwmfire.dylib or libwmfire.so) [here](https://github.com/RHESSys/RHESSys/blob/develop/util/FIRE/readme_boost_install_directions.txt)
3. Once **libwmfire.dylib** is created, copy it to the **lib** directory described above.    
4. If following standard suggested directory structure and you keep all RHESSys executables (i.e. rhessys7.1) in a **bin** directory (or similar), copy libwmfire.dylib to the **bin** directory - or alternatively, to a directory where the rhessys version (i.e. rhessys7.1) can find libwmfire.dylib when you call rhessysX (i.e. the scripts directory or wherever you are running the rhessys command line from).    
If you copy libwmfire.dylib to a directory such as **bin**, then make sure you have the path to that directory included in your .bash_profile (or similar).    
(For example, our standard directory structure is to create a directory named bin at the same level where the downloaded code is, i.e. a RHESSys directory that holds the rhessys_git directory and a bin directory where we keep all RHESSys related executables:    
> RHESSys/rhessys_git/code files (i.e. rhessys, util)    
> RHESSys/bin/executables (i.e. rhessys7.0, rhessys7.1.1)    
5. When you compile RHESSys-WMfire with the _make wmfire='T'_ command, the resulting executable will be given the same name as if it was compiled without wmfire. You make want to rename the rhessys executable compiled with wmfire to distinguish it from versions compiled without fire, i.e. rhessys7.1fire.    

### Running RHESSys-WMFire    





