# Daysim Activity-Based Model

Daysim is a travel demand microsimulation software package that works in conjunction with network modeling software packages to forecast a population’s response to changes in transport infrastructure and policy.  Daysim uses an integrated system of discrete choice models to simulate long term choices for each household, and the activity and travel choices for a 24 hour period for each household member. It uses 48 half-hour time periods across the day as the basic units of temporal resolution, and uses either individual parcels of land or block-sized microzones as the basic units of spatial resolution.  Daysim is licensed under an [open source](https://github.com/RSGInc/DaySim/blob/master/license.txt) license.

## Quick Start
  - Clone this repository to your computer via the https://github.com/RSGInc/DaySim.git URL
  - Build with Microsoft Visual Studio Community 2017 or later
  - Open DaySim.sln solution
  - Build + Rebuild Solution outputs DaySim_dist\DaySim.exe and additional program resources.  Make sure to build solution configuration x64.
  - Run via the command line: `DaySim.exe -c configuration.xml`
  - Check version: `DaySim.exe --version `
  - The Python project within the solution is used for the test system

## Model Design
  - Journal of Choice Modelling [paper](https://www.sciencedirect.com/science/article/pii/S1755534513700277) on SACSIM (the first implementation of DaySim for Sacramento)
  - John Bowman's [website](http://jbowman.net/) has many papers related to DaySim's model design

## User's Guide
The Daysim User's Guide contains information on the models, the software architecture, the input files, and the output files.
  - [Input Data](docs/Daysim%20Input%20Data%20File%20Documentation.docx)
  - [Changes to handle AVs and paid ride share mode](docs/Documentation%20of%20DaySim%20changes%20to%20handle%20AVs%20and%20paid%20ride%20share%20mode.docx)
  - [KNR and TNC to transit implementation](docs/DaySim%20kiss%20and%20ride%20implementation%20notes.docx)
  - [Model Variable Descriptions](docs/Daysim%20model%20variable%20descriptions.xlsx)
  - [2.1 Users Guide](docs/Daysim2.1%20Users%20Guide.xlsx) (circa 2016)
  - [Developer's Guide](docs/DaySim%20Developer's%20Guide.docx) (circa 2015)
  - [Standard Technical Documentation](docs/DaySim%20Standard%20Technical%20Documentation.docx) (circa 2015)
  - [[Estimation Mode|Estimation-Mode]]
  - [[Distributed Setup|Distributed-Setup]]

## Continuous Integration System
Daysim is under continuous integration, which means revisions to the software are automatically checked against a set of tests in order to ensure revisions are working correctly.  Our test system contains multiple regional Daysim models in order to get good test coverage.  More information on the test system is below.

 - [Our Automated Testing System](Our-Automated-Testing-System)
 - [Adding a New Test](Adding-a-New-Test)
 - [Test Server Setup](Test-Server-Setup)
 - [Committing to Daysim](Committing-to-Daysim)
 - [Easy Regression Tests](Easy-Regression-Tests)
 - [CI Test System TRB Poster](docs/Daysim_CI_TRB_Poster.pdf)

## Region Specific Code
Daysim can be customized for region specific modeling by creating a region specific DLL
with methods that override default behavior.  See [Region Specific Code](Region-Specific-Code)
for more information.

## Maintenance & Support Program
RSG offers a Daysim [maintenance & support](Maintenance) program to ensure your regional implementation of Daysim stays current, works with new updates, and provides you with a fixed amount of technical support.
