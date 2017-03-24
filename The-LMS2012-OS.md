# LMS2012 OS Program
The sources for the compilation of the LMS2012 program are grabbed from ```~/projects/lms2012/lms2012/Linux_AM1808```
This directory contains all files that the EV3 'OS' utilizes during normal operation. 

If only the addition of finished programs are needed, simply adding them to their respective areas and remaking the lms2012 program should suffice.

##### IMPORTANT
These 'finished' programs are sourced from the ```~/projects/lms2012/lmssrc``` directory. It is this directory that contains the files necessary for the building of the LMS2012 program. 

## Important Directories
Notably, the following directories are of interest:
- prjs
- sys
- tools

### prjs (Projects)
This directory contains projects each held in their own respective directories. The default program to demonstrate brick capabilities is saved under ```BrkProg_SAVE```. I have also included a ```HelloWorld``` project assembled from pure BYTECODE. 

All additional programmed ...ahem... programs should be added in this manner:
``` prjs ---- <program-name> ---- <program file(s)> ````
Since there is a assembler loaded onto the file system of the EV3, it's possible to connect to the brick to program and asssemble. Just be aware that you'll be at the mercy of the bricks clock speed.   
  
### sys (system)
This directory contains core components that the LMS2012 program requires to run. It also includes brick information, scripts that can be invoked at startup, compiled UI components, and many more essential portions of the overlaying OS. 

### tools (... tools)
This directory contains the components found under the wrench icons in the main UI. Because of this any additions to settings, such as adding methods for UI user accessibility modes, should be added here.  
