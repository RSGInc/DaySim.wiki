# Daysim Activity-Based Model

Daysim is a travel demand microsimulation software package that works in conjunction with network modeling software packages to forecast a population’s response to changes in transport infrastructure and policy.  Daysim uses an integrated system of discrete choice models to simulate long term choices for each household, and the activity and travel choices for a 24 hour period for each household member. It uses 48 half-hour time periods across the day as the basic units of temporal resolution, and uses either individual parcels of land or block-sized microzones as the basic units of spatial resolution.  Daysim is [open source](https://github.com/RSGInc/DaySim/blob/master/license.txt).

## User's Guide
The Daysim User's Guide contains information on the models, the software architecture, the input files, and the output files. 
  - [DaySim Developer's Guide](docs/DaySim Developer's Guide.docx)
  - [DaySim Standard Technical Documentation](docs/DaySim Standard Technical Documentation.docx)
  - [Daysim 2.1 Users Guide](docs/Daysim2.1 Users Guide.xlsx)
  - [Daysim 2.0 Users Guide](docs/Daysim2.0 Users Guide.xlsx)
  - [Daysim 1.8 Users Guide](docs/Daysim1.8 Users Guide.xlsx)
 
## Continuous Integration System
Daysim is under continuous integration, which means revisions to the software are automatically checked against a set of tests to ensure the revisions are working correctly.  Our test system contains multiple regional Daysim models in order to get good test coverage.  More information on the test system is below.

 - [Automated testing] (Automated testing)
 - [Testing](Testing)
 - [Creating regression tests](Creating-regression-tests)

## Development Road map
Our current set of significant DaySim software revisions are below:

 - [Simplify Data Structures](Simplify Data Structures)
 - [Lightweight Versioning](Lightweight Versioning)
 - [Speedup Daysim](Speedup Daysim)
