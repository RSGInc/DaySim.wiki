This page describes the road map for significant DaySim software revisions.

#Simplify Data Structures

## Need
Daysim data structures, such as the tour classes, are overly complex, and are therefore difficult to manage across regions.  We need to simplify the data structures so they are easier to manage and adapt as Daysim evolves for new/existing purposes.

## Current Example
There are currently 8 class DomainModels for representing a tour in Daysim Actum for example:

```
ITour, ITourWrapper, IActumTour, IActumTourWrapper - interfaces
Tour, TourWrapper, ActumTour, ActumTourWrapper - actual objects
```

 - Tour contains just fields and defines what the input file and output file for a tour contains.
 - TourWrapper contains all the additional logic, methods, etc around the basic tour class
 - The Actum classes just add additional Actum fields and methods

## Solution
  - remove all the interfaces - ITour, ITourWrapper, IActumTour, IActumTourWrapper
  - remove the Actum specific classes - ActumTour, ActumTourWrapper
  - from now on, add any new fields and methods to only Tour and TourWrapper since these are the only remaining classes
  - previously the tour class fields was also used for specifying what fields to read and write when doing tour I/O.  This will be different in the future, so the tour field can contain stuff that is not required for the specific implementation.  Moving forward, what fields are actually in the input file will specify what fields to read in, and any non-null fields will be written out.  The domain model classes will therefore contain all fields required for all Daysim implementations, but the input files don't have to. 
  - from now on, developers don't remove or override fields, they only add additional fields if needed.
  - LATER: we will add Actum fields and methods back in to Tour and TourWrapper once Actum is funded again.

#Lightweight Versioning

From [PSRC Daysim Project](https://github.com/psrc/Daysim/issues/5)

# Problem

Since most Daysim installations in use (PSRC, Nashville, DVRPC, SFCTA, etc.) share almost the exact same code base, RSG decided to move all the previously branched client versions into the master branch and deal with differences within each class.  When a client specific revision was needed, a new Global.Configuration.CLIENT (such as PSRC) property was added along with any new code.  These client specific code blocks can be found in the sub-model classes as well as the PathType model, which defines how path LOS by mode is calculated.

This approach of adding client specific code blocks works ok, but gets a little messy due to a few issues:
  1. There is a default path through the code that can be difficult to see and understand
  1. Adding a new client block means ensuring the client checks don’t break other client installations
  1. Sometimes multiple client checks are needed in multiple spots

Since the client specific code blocks to-date have only been in the sub-model utility specifications and path type class, it makes sense to add a simple versioning system that will work for multiple clients and even multiple versions (for example if Nashville wants a Nashville version 2 code change).  
To better understand the problem, here is the list of current client specific code blocks:
  1. Daysim\ChoiceModels\Default\Models\OtherTourDestinationModel.cs(322):  if (Global.Configuration.PSRC == true) {
  1. Daysim\ChoiceModels\Default\Models\WorkLocationModel.cs(253):  if (Global.Configuration.PSRC == true) {
  1. Daysim\ChoiceModels\H\Models\WorkLocationModel.cs(233):  if (Global.Configuration.PSRC == true)
  1. Daysim\Engine.cs(960):  if (Global.Configuration.PSRC) {
  1. Daysim.Framework\Roster\HDF5SkimFileReader.cs(66):  if (Global.Configuration.PSRC)
  1. Daysim\PathTypeModels\PathTypeModel.cs(1042):  Global.Configuration.PSRC == false &&
  1. Daysim\PathTypeModels\PathTypeModel.cs(1087):  else if (Global.Configuration.PSRC == true)
  1. Daysim\PathTypeModels\PathTypeModel.cs(1043):  Global.Configuration.DVRPC == false &&
  1. Daysim\PathTypeModels\PathTypeModel.cs(1065):  else if (Global.Configuration.DVRPC == true)
  1. Daysim\PathTypeModels\PathTypeModel.cs(1044):  Global.Configuration.Nashville == false)
  1. Daysim\PathTypeModels\PathTypeModel.cs(1101):  else if (Global.Configuration.Nashville == true)

The only sub-models with client specific code blocks currently are the OtherTourDestinationModel and WorkLocationModel model, which both contain client code blocks in SetUtilities.  The Engine and HDF5SkimFileReader classes should be cleaned up so the “PSRC” code block is made a generic property that anyone can use (i.e. they should be renamed to LoadNodeDistancesFromHDF5 and ScaleHDF5SkimValues for example).  The PathTypeModel has all three client specific code blocks, but only in the GetTransitPath method.  

# Proposed Solution
The proposed solution is to allow versions of methods since it is methods that need to be overridden for lightweight Daysim versioning.  A method versioning system instead of a class-based, code block, or other approach is proposed since gives the developer confidence about the scope of revisions, while at the same time, not requiring class inheritance, which makes the code overly complex for these lightweight revisions.  The proposed solution is to:

   - Add a VERSIONS constant array to each class that needs method versions.  The versions are class (i.e. sub-model and pathtype model) specific so a client installation could use different versions of different methods as needed.

`public static readonly string[] VERSIONS = { "DEFAULT", "PSRC1" };`

   - For each class, add a new property to the properties file with the version being used:

`Global.Configuration.WorkLocationModel.Version = DEFAULT`

   - Replace any method containing a current Global.Configuration.CLIENT (DVRPC, PSRC, Nashville) setting with a simple switch statement that operates on the class specific version setting and calls the default method by default for backwards compatibility:

````
public void SetUtilities(ISampleItem sampleItem, int sampleFrequency) {

          switch (Global.Configuration.WorkLocationChoice.Version)
          {
                    case VERSIONS['DEFAULT']:
                        SetUtilities_DEFAULT(sampleItem, sampleFrequency);
                        return;
                    case VERSIONS['PSRC1']:
                        SetUtilities_PSRC1(sampleItem, sampleFrequency);
                        return;
                    default:
                        SetUtilities_DEFAULT(sampleItem, sampleFrequency);
                        return;
           }
           
       }
            
       public void SetUtilities_DEFAULT(ISampleItem sampleItem, int sampleFrequency) {}
       public void SetUtilities_PSRC1(ISampleItem sampleItem, int sampleFrequency) {}
```
   - Copy the default method, or whatever method you want to start with, rename it, and make revisions.

The version switch can be added to any method, including RunModel(), SetUtilities(), GetTransitPath(), RunWalkBikeModel() for future walk/bike network LOS revisions, etc.

A slight variation on the approach is to add a single ClientName property instead of a separate property for each method, and then the switch statement would only have extra entries for custom versions, otherwise it would go to the default.

```
       switch (Global.Configuration.ClientName)
       {
             case CLIENTS['PSRC']:
                 SetUtilities_PSRC(sampleItem, sampleFrequency);
                 return;
             default:
                 SetUtilities_DEFAULT(sampleItem, sampleFrequency);
                 return;
       }
```
