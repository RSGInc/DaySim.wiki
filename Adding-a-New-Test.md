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
  - Copy the DaySimSummaries_regress folder from [this repository](https://github.com/RSGInc/DaySim/tree/master/DaySim.Tests/DaySim.Tests.external/DaySimSummaries_regress)
  - Configure it to work with your region by editing the daysim_output_config.template file settings at the top, rename the script to .R
  - Run main.R to ensure the summaries work.
  - Use the Daysim output files as the survey/reference input files as well.  This is done by setting DAYSIM_REFERENCE_OUTPUTS to the same folder as DAYSIM_NEW_OUTPUTS, as shown below:

```
DAYSIM_NEW_OUTPUTS = $daysim_new_outputs  # "../outputs"
DAYSIM_REFERENCE_OUTPUTS = $daysim_reference_outputs  # "output"
DAYSIM_SUMMARIES_OUTPUTS = $daysim_summaries_outputs  # "output"
```
  - Successfully run main.R and keep the output files since these need to be committed as well
  - Commit the whole folder to the repository for testing

### Clone the repository to the test server
  - Clone the repository to the Daysim test server [regression test folder](https://github.com/RSGInc/DaySim/wiki/Our%20Automated%20Testing%20System)

### Run test system to confirm the new test works - both Daysim and the DaySim summaries
  - Open Jenkins
  - Go to New Item and copy an existing region job with the "Copy existing job" option
  - Add the new region job to the overall Daysim (all regions) job or the DaySim one region test job
  - Select Build Now from the menu on the left
  - Review the build log by selecting Console Output
  - If pass, your test is now part of the continuous integration system and will be run every time someone commits a change to Daysim!
  