## Steps to Commit a Change to Daysim

  1. Create an [issue](https://github.com/RSGInc/DaySim/issues) describing the problem/issue/bug
  2. Commit all changes for the issue to a new branch, named something related to the problem/issue/bug
  3. When ready to add these into Daysim proper, commit the changes to the develop branch
  4. A commit to the develop branch automatically runs the [test system](Our%20Automated%20Testing%20System)
  5. If pass, then the test system merges develop with master, builds the Daysim exe with a new version #, and commits the exe.  Close the issue if applicable. 
  6. If fail, the Daysim development team is informed
  
Note that the master branch is write protected and can only be written to by a develop branch merge after passing the tests.