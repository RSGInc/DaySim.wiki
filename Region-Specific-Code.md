Region specific revisions to Daysim are handled by a region specific DLL that is called at runtime and overloads default Daysim methods.

# Overview

The basic idea is that each method in Daysim can be overridden by a method defined in a region specific project.  The region specific methods are built into a DLL that is loaded at runtime.  All the region specific code is stored in a region specific solution under the [DaySim.Customizations](https://github.com/RSGInc/DaySim/tree/develop/DaySim.Customizations) folder.  There are currently region specific DLLs for PSRC, Nashville, and DVRPC.  

These region specific projects are included in the master Daysim project since they are part of Daysim proper.  They are also built and tested as part of the CI system.  

In order to run Daysim with a region specific DLL, you need to add the following property to the config file:

```
CustomizationDll=PSRC.dll
```

