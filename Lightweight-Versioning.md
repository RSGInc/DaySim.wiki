# Problem

Since most Daysim installations in use (PSRC, Nashville, DVRPC, SFCTA, etc.) share almost the exact same code base, RSG decided to move all the previously branched client versions into the master branch and deal with differences within each class.  When a client specific revision was needed, a new Global.Configuration.CLIENT (such as PSRC) property was added along with any new code.  These client specific code blocks can be found in the sub-model classes as well as the PathType model, which defines how path LOS by mode is calculated.

This approach of adding client specific code blocks works ok, but gets a little messy due to a few issues:
  1. There is a default path through the code that can be difficult to see and understand
  1. Adding a new client block means ensuring the client checks don’t break other client installations
  1. Sometimes multiple client checks are needed in multiple spots

Since the client specific code blocks to-date have only been in the sub-model utility specifications and path type class, it makes sense to add a simple versioning system that will work for multiple clients and even multiple versions (for example if Nashville wants a Nashville version 2 code change).  

# Example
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

# Solution
The proposed solution is to allow versions of methods since it is methods that need to be overridden for lightweight Daysim versioning.  A method versioning system instead of a class-based, code block, or other approach is proposed since gives the developer confidence about the scope of revisions, while at the same time, not requiring class inheritance, which makes the code overly complex for these lightweight revisions.  The proposed solution is to:

   - Add a switch statement to a client specific method based on a global ClientName and default to the default method
   - Only add when needed
   - Replace any method containing a current Global.Configuration.CLIENT (DVRPC, PSRC, Nashville) setting with a simple switch statement:

````
public void SetUtilities(ISampleItem sampleItem, int sampleFrequency) {

         switch (Global.Configuration.ClientName)
         {
             case 'PSRC':
                 SetUtilities_PSRC(sampleItem, sampleFrequency);
                 return;
             default:
                 SetUtilities_DEFAULT(sampleItem, sampleFrequency);
                 return;
         }
           
       }
            
       public void SetUtilities_DEFAULT(ISampleItem sampleItem, int sampleFrequency) {}
       public void SetUtilities_PSRC(ISampleItem sampleItem, int sampleFrequency) {}
```
   - Copy the default method, or whatever method you want to start with, rename it, and make revisions.
   - It is best to create the switch statement for the minimum configurable unit in order to duplicate as little code as possible.

# Likely Methods 
The version switch can be added to any method, including:
  - RunModel()
  - SetUtilities()
  - GetTransitPath()
  - RunWalkBikeModel()

# PathType
The existing PathType model already has an approach to lightweight versioning which is not used.  In addition to the PathType class, there is a PathTypeModel_override class.  This class is a template for the developer to use for client specific implementations.  In order to use this, Daysim must be recompiled and a new property specifying the PathType class to use must be specified.

Once the method switch statement is added, this class will be deleted.  

# See Also
These two issues are waiting on lightweight versioning:
  - https://github.com/RSGInc/DaySim/issues/56
  - https://github.com/RSGInc/DaySim/issues/49