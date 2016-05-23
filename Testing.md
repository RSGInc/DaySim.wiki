#Peter notes
Need to run Jenkins on a machine that has appropriate software installed for Daysim including MSBuild from Microsoft
Installed latest Jenkins in the 1.6.x family. Had a problem with the 2.x version because did not show MSBuild section in configuration after installing MSBuild plugin.First link from this search should find it: https://www.google.com/search?q=msbuild+tools

Jenkins plugins needed:
GitHub (this will cause many other plugins to be installed)
MSBuild

Because we don't have system any 'real clients' currently setup for regression testing, took old version Nashville that Ben sent to Ariel in Nov 2015 and renamed to DaySim_test_model and stored on the WRJMDLPPW01 server in directory e:\
Projects






