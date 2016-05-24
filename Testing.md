# How to setup a testing server for Daysim
* you will need to have administrator access
* need to install dotnet framework or better used by Daysim. Current is 4.6.1
* need to install Microsfoft Build Tools. I got them from here: https://www.microsoft.com/en-us/download/details.aspx?id=48159
* need to install Python 3.x. I recommend Anaconda 3.5+. Needs to be installed for all users and be in path
* need to install Jenkins 2.6.x

## Plugins for Jenkins:
* git
* github
* msbuild
* ShiningPanda (for Python)
* SCM Sync Configuration Plugin (so that changes to the Jenkins job configuration can be checked into Git)

### Plugins configuration
Each of the ones above need some fairly obvious configuration such as location of Git, location of MSBuild.exe, location of Python

### Next task is to import the Daysim job. This is stored in Git along with the Daysim code. The basic idea is that Jenkins keeps jobs as subfolders (for example in C:\Program Files (x86)\Jenkins\jobs)

