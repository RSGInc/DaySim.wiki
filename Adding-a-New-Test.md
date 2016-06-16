It is expected that every Daysim regional data folder will be stored in its own GitHub repository.

Any server that is setup as a Jenkins test folder will have a folder called 'regional_data' in a fixed specified location that the Jenkins server will be configured to send as a parameter to the python script regress_subfolders.py which is included in the DaySim code GitHub repo.

This will look in all subdirectories of 'regional_data' for any file that has ‘_regress’ in the file name right before the extension (e.g. configuration_regress.xml)

If the extension is .xml or .properties it will assume this is a DaySim configuration file and run DaySim

If the extension is .py or .R I will call python or R passing the file and look for return code of 0 to indicate passing. Note: this would require that ‘python’ and ‘Rscript’ be in your path.

This has the additional virtue of supporting an arbitrary number of test files so you could have ‘configuration_shadow_pricing_regress.xml’ and ‘configuration_no_shadow_pricing_regress.xml’ and any additional variations (like workSchool) and ALL would be run automatically.

Note: every DaySim configuration file should specify unique output, working, and estimation directories. A reasonable convention is that the directories are prepended with the basename of the configuration file (e.g. configuration_workschool_regress_working).

Note: I learned from Nagendra that the configuration_workschool.xml and configuration.xml DO have the same working directory because the generated shadow_prices are used as input. This should be avoided -- Mark would like to add configuration params for specifying the shadow price input location. I create issue #60 for this

