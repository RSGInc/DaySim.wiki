# How to setup a testing server for Daysim
* you will need to have administrator access
* need to install dotnet framework or better used by Daysim. Current is 4.6.1
* need to install Microsfoft Build Tools. I got them from here: https://www.microsoft.com/en-us/download/details.aspx?id=48159
* need to install Python 3.x. I recommend Anaconda 3.5+. The Jenkins configuration will need to reference install location so your call whether to install just for yourself or for all users (which will put it at C:\Anaconda3)
* need to install Jenkins 2.6.x
* need to install git
* need to install git-lfs https://git-lfs.github.com/ (large file storage)

## Plugins for Jenkins:
* git
* github
* msbuild
* ShiningPanda (for Python)
* SCM Sync Configuration Plugin (so that changes to the Jenkins job configuration can be checked into Git)

### Plugins configuration
Each of the ones above need some fairly obvious configuration such as location of Git, location of MSBuild.exe, location of Python.
Note: the configuration of MSBuild has a weird quirk/bug: Under 'Manage Jenkins'->'Global Tool Configuration'->MSBuild->'Add MSBuild' there is an input for the 'Path to MSBuild'. It is ambiguous whether it means the path to the directory containing MSBuild.exe or the full path to the executable. If you put the full path to the excecutable it shows an error: 'C:\Program Files (x86)\MSBuild\14.0\Bin\MSBuild.exe is not a directory on the Jenkins master (but perhaps it exists on some agents)' **HOWEVER** this is actually what is needed to make it work!

### Next task is to import the Daysim job. This is stored in Git along with the Daysim code. The basic idea is that Jenkins keeps jobs as subfolders (for example in C:\Program Files (x86)\Jenkins\jobs)

