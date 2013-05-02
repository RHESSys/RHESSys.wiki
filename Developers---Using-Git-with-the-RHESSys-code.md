To first download the code, see the "How to get RHESSys" page, under the Developers section

2. Check it out: Changing to the develop branch

	To switch to the develop branch, use the "checkout" Git command:
	
	U> git checkout develop
	
	You can always check what branch you are currently sitting in using the "branch" 	command as
	follows:
	
	U> git branch --all
	
	The active branch will be labeled with a "*"

3. Branching out: Creating a feature branch

	The develop branch already exists in the GitHub RHESSys repository, so you can set
	this branch as active once you clone the repository to you computer.  While you can
	commit your changes to the develop branch in your local repository, you may wish
	to create a feature branch to organize the code for a particular feature.  To create
	feature branch, use the "checkout" command as follows:
	
	U> git checkout -b myfeature develop
	
	This will create a branch, off of the "develop" branch, named "myfeature", and will
	switch into the new branch.  Note that a feature branch is meant only to exist
	in your local repository, and not pushed to the remote GitHub repository.
	
4. Managing your affairs: Working with files under version control in your local repository
	
	To add a file (or a directory of files and directories) to your local repository, use
	the "add" command:
	
	U> git add <file>
	
	To change the name (i.e. move) of a file under version control, use the "git mv" 
	command:
	
	U> git mv <file>
	
	Note that Git doesn't track directories, but you can still change the name of a 
	directory that has files under version control using "git mv"
	
	To delete files under version control, use the "git rm" command:
	
	U> git rm <file>
	
5. Making a commitment: Committing changes to your local repository

	Unlike in a centralized version control system, each Git user has their own 
	local repository and can make numerous commits to this local repository before pushing
	your changes to the repository stored at GitHub, thereby sharing your changes with
	others.
	
	Before you commit to your local repository, it is always a good idea to check the 
	status of your repository:
	
	U> git status
	
	The status command will list what files have been modified since the last commit, it
	will also list any files that are not under version control (i.e. any new files you
	you may have created).
	
	To stage a file or files for committing, use the "add" command:
	
	U> git add <file1> <file2> ... <fileN>
	
	Once you have staged new and existing files for commit, you can use the "commit" 
	command:
	
	U> git commit
	
	This will commit changes to all files in your local repository currently staged for commit;
	the commit will be made to the active branch in your local repository (i.e. either to a 
	feature branch or to the develop branch).  You can also commit individual files as 
	follows:
	
	U> git commit <file1> <file2> ... <fileN>
	
	You will be prompted to enter a commit message; you can also include a one-line commit 
	message from the command line:
	
	U> git commit -m "My commit message"
	
	No matter how you specify the commit message, this message should succinctly describe 
	the changes you made to each file included in the commit.  Note that you can reference
	issue numbers in the RHESSys GitHub issue tracker in your commit messages, to do so
	type one of the following words in your message--fixes, fixed, close, closes, closed--
	followed by the issue number, for example "fixes #2".  We strongly recommend the use
	of the GitHub issue tracker to help track feature enhancements and bug fixes.
	
	Once you have saved the commit message and exited your editor (if the message was not 
	specified on the command line) the commit will complete.  Note that this commit was 
	done against the active branch in your local repository.  Most developers will only make 
	commits against the "develop" repository.  Typically only the release manager will 
	make commits against the "master" repository.

6. Pulling yourself together: Merging your feature branch back to develop

	When you've tested the code for your new feature and committed all the changes to
	your feature branch, you can merge your feature branch with the local develop branch;
	this will allow you to integrate your feature into the develop branch on the GitHub
	repository, and therefore allow others to use your new feature.
	
	When merging branches in Git, you always merge into the active branch.  To merge into
	the develop branch, first activate that branch:
	
	U> git checkout develop
	
	Now to merge your feature branch:
	
	U> git merge myfeature
	
	When you are have merged the feature, you can delete by:
	
	U> git branch -d myfeature
	
7. Think local, act remote: Pushing your changes to GitHub

	When you have code that you wish to contribute back to the RHESSys develop branch
	on the repository hosted on GitHub, you "push" your changes using the "git push"
	command:
	
	U> git push origin develop
	
	This pushes the changes made to your local develop branch into the develop branch
	on the remote repository hosted at GitHub.

8. You've got a pull on me: Updating your repository to reflect changes to the remote
   GitHub repository

	From time to time it is necessary to update your local repository with changes from
	the remote repository hosted on GitHub; do this with the "pull" command:
	
	U> git pull
	
	It is also often necessary to perform a pull when you are pushing changes from your
	local repository to the remote GitHub repository.  This happens when the remote
	repository has changed since you cloned it to your local machine, or since you have
	last performed a pull.
	
	If you have committed to your local repository changes to files that have also 
	changed in the remote repository, Git will mark these files as conflicted.  You will
	have to manually reconcile these conflicts before you can take further actions.
