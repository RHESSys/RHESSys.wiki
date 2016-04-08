The source code for RHESSys and information on how to download the various tools for use with RHESSys are hosted on GitHub.

Download the code:    
1. [Zip file via webpage](#zip-file)    
2. [Clone the code via the GitHub client](#clone-via-github-client)

### Zip file    
For users that simply want to download the most recent version of the code for use - and are not interested in code development or reqular code updates, you can download a zip file of the latest version of the code here: https://github.com/RHESSys/RHESSys
* the above link will take you to the most recently released versions
* make sure the branch is on **MASTER**
* in the right hand column, click **Download ZIP**
![](https://cloud.githubusercontent.com/assets/3721146/10035929/c5e6fa48-6154-11e5-94ba-aa615928ff6b.jpg)
* move the file to the directory where you want to keep the RHESSys files , i.e. create a RHESSys directory on your hard drive 
* untar/unzip the master.zip file 
* contents:
<br />cf (create flowpaths) 
<br />g2w (grass to world) 
<br />rhessys (rhessys code file) 
<br />utils (contains additional helpful utilities)
<br />makefile (To be used for global installation - you must be signed in as root to use this makefile, not the recommended method. This makefile is not regularly updated.    
Recommended: Local installation - each program subdirectory contains an independent makefile to compile each program individually).
<br />README.md (documentation)
* See the [Installing RHESSys and associated programs](https://github.com/RHESSys/RHESSys/wiki/Installing-RHESSys-and-associated-programs---Mac-OS-X) page for instructions on how to compile the binaries in order to run RHESSys


### Clone via GitHub client
RHESSys now uses Git for version control.  These instructions assume that you have 
installed Git.  We recommend you use your operating system's package manager (For OS X 
you can use either Homebrew or MacPorts). You can also download Git binaries from 
http://git-scm.com/downloads.

Git is a distributed version control system.  For users familiar with centralized version
control systems such as Subversion, there are many guides to help you learn Git (e.g.
http://git.or.cz/course/svn.html).

1. Downloading RHESSys code using Git: Cloning the repository
	
	Before you can start developing RHESSys, you must clone the RHESSys source
	code from the Git repository hosted on GitHub.
	
	To clone to a directory named rhessys_git, type the following:
	
	U> git clone https://github.com/RHESSys/RHESSys.git rhessys_git
	
	This will clone the repository to your local computer, and will configure the GitHub
	RHESSys repository as a remote repository named "origin". By convention, the RHESSys
	repository located on GitHub is the authoritative source of the RHESSys sourcecode.
	
RHESSys code is organized in two branches within the Git repository.  Day-to-day 
development takes place in the "develop" branch.  RHESSys releases are periodically
made by merging the develop branch with the "master" branch; each release is signified
by a tag.  Both the develop and master branches exist on each developer's local 
repository as well on the GitHub repository.  Developers may wish to create "feature"
branches on their local repositories to help better organize the work they are doing.

This branching model--master, develop, and feature branches--is a simplified version of
that described in "A successful Git branching model" 
(http://nvie.com/posts/a-successful-git-branching-model/).  This short document also
explains how Git works; it is highly recommended that RHESSys developers read this
document.  The following instructions draw heavily on the above branching model.