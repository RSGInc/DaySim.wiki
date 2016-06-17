The steps to add a new test (i.e. region with tests) are below.

### Create repository
  - Create a GitHub repository call '**region**_daysim_test'.  If within RSG, create a private repository.

### Commit inputs and outputs
  - Confirm that the setup works with the latest Daysim build before pushing it to GitHub!
  - Daysim needs to be run from the same folder as the configuration file
  - Name the configuration file something like configuration_regress.properties
  - Set a small sample rate so the test runs faster than a model run
  - Commit all inputs required to run Daysim; you will likely need [Git LFS](https://git-lfs.github.com)
  - Commit all outputs from your run since these are used for testing

### Create Daysim summaries regression test inputs
  - Copy the DaySimSummaries_regress folder from another Daysim test repository such as [PSRC](https://github.com/RSGInc/psrc_daysim_test)
  - Configure it to work with your region - i.e. set districts, make sure the skim reader works with your skim formats, etc
  - The daysim_output_config.template file will be de-templified and saved to daysim_output_config.R by the regression test system.  Configure the .R version and test running main.R to ensure it works.
  - Use the Daysim output files as the survey/reference input files as well.  This is done by copying the Daysim output files into the data folder with the file names referenced in the config folder.  This can also be done by setting DAYSIM_REFERENCE_OUTPUTS to the same folder as DAYSIM_NEW_OUTPUTS, as shown below:

```
DAYSIM_NEW_OUTPUTS = $daysim_new_outputs  # "../outputs"
DAYSIM_REFERENCE_OUTPUTS = $daysim_reference_outputs  # "output"
DAYSIM_SUMMARIES_OUTPUTS = $daysim_summaries_outputs  # "output"
```
  - Successfully run main.R and keep the output files since these will be commited since they are required to exist when running the R programs
  - Commit the whole folder to the repository for testing

### Clone the repository to the test server
  - Clone the repository to the Daysim test server [regression test folder](https://github.com/RSGInc/DaySim/wiki/Our%20Automated%20Testing%20System)

### Run test system to confirm the new test works
  - Run Jenkins to confirm your new test runs - both Daysim and the DaySim summaries
      - Log in to Jenkins
      - Select the Daysim job
      - Select Build Now from the menu on the left
  - Review the build log reviewing the Console Output
  - If pass, your test is now part of the continuous integration system and will be run every time someone commits a change to Daysim!
  