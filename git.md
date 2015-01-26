# GIT

Git is a fast and scalable Distributed Revision Control System. Developed in 2005 by Linus Torvalds for use with the Linux Kernel, Git has become the most widely used VCS in software development. 

## Distributed Revision Control

Revision Control Systems essentially keep a history of any and all work done on a project. Distributed Revision Control is the counterpart to traditional centralized revision control. In centralized revision control, there is a single code repository hosted on a server, clients checkout working copies of the code, edit it, and then update the server repo to the current version. In distributed systems, each client has a fully functional repository to work on, which can be merged with the server repository.   

![](http://img.thedailywtf.com/images/201109/scm/dcm2.png)

The benefits to Distributed Version Control include: 
* No network required
* Faster operations
* Allows private work without having to publish
* Removes the risk of having the server be a single point of failure
* Still allows centralized control of the server "release" version of the project


Torvalds Google Talk on Git circa  2007https://www.youtube.com/watch?v=4XpnKHJAok8  
Well referenced wikipedia page on GIT   http://en.wikipedia.org/wiki/Git_%28software%29#cite_note-kernel_SCM_saga-6

#GET to know GIT  

The following will cover the basics of using GIT via command line on any linux or unix machine or emulation. Please note there are many alternative ways for accomplishing these tasks, and many of these commands can be slightly edited to accomplish more specific goals.

##Initializing 

To initialize a project or directory as a git repo, simply navigate to the directory and type the command

>git init

That's it! This directory is now a working git repo

##Cloning

If instead of initializing your own git repo, you want to begin working on an existing one, simply navigate to the directory you want to host the repo, and type the command

>git clone "repo address"

Where <repo address> can be an HTTP web address like  

>git clone "https://github.com/CourseReps/ECEN489-Spring2015"

or an SSH server address like 

>git clone ssh://john@example.com/path/to/my-project.git


##Adding, Removing, and Committing

Git is used to keep a history of the repo. In order to do so, every time something in an initialized repo is changed at all, these changes must be saved to the repo history. This is done through commits. In the following example, a basic add, remove, and commit will be done. 

Your new favorite git command should be 

>git status

This command will show you the current state of the repo, files to be added, and files staged for commits. It's good practice to use git status to verify your current state as you go. 

Say we have 2 files in our repo (java1.java and java2.java) that we have edited, but we only want to save java1 to the repo history. We will do this in two different ways.

>git add java1.java  

>git commit -m "committing java1 to history"

or

>git *.java   

>git status  

>git rm java2.java  

>git commit -m "committing java1 to history"  


Both result in the same outcome. This is the basic flow of committing changes. 




