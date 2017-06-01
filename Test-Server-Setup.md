### Setup
* .Net framework used by Daysim
* Microsoft Build Tools: https://www.microsoft.com/en-us/download/details.aspx?id=48159
* Anaconda Python 3.5+. The Jenkins configuration needs to reference the install location (i.e. C:\Anaconda3)
* Jenkins 2.x.x
* git
* git-lfs (large file storage): https://git-lfs.github.com 

###  Required plugins for Jenkins:
* git
* github
* msbuild
* ShiningPanda (for Python)
* SCM Sync Configuration Plugin (so that changes to the Jenkins job configuration can be checked into Git)

### Git setup
Git user `DaySim-Jenkins-user` has admin rights on the DaySim github repo and is connected to the user account `daysim_jenkins_user`.

### Setup a Daysim job for Jenkins to run
The Daysim test job is stored in Git along with the Daysim code.  It is a Python program.  Jenkins keeps jobs as subfolders.

```
python Daysim.Tests\Daysim.Tests.external\compare_output_directories\regress_subfolders.py --regional_data_directory "e:\rd\psrc_days_test-git" 
```

### Starting, Stopping, and Restarting Jenkins
Go to the Jenkins install directory - `E:\Projects\DaySim\Jenkins_for_DaySim` - and run the appropriate command:
  - jenkins.exe stop
  - jenkins.exe start
  - jenkins.exe restart

Or Start + Administrative Tools + Services and start Jenkins.exe.  The service is attached to the `daysim_jenkins_user` user account and can therefore only be started with the appropriate admin rights.

Check that the server is running at [http://wrjmdlppw01.rsginc.com:8080/job/DaySim_all_regions](http://wrjmdlppw01.rsginc.com:8080/job/DaySim_all_regions)