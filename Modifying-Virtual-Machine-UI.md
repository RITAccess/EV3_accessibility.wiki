### Sources
The lmssrc directory contains the UI bytecode sources that run on the virtual machine, these are the files targeted for development. During recompilation the updater script pulls from the path 'lms2012/lms2012/Linux_AM1808' for system files located in the 'sys' directory of that same path.

### Targeting
The UI.lms bytecode file contains core functions for handling UI notifications and background processes such as:

 * Startup

 * Powering down

These files may be edited to enable new functionalities in the overlaying UI instantiation on the Virtual Machine. However it would seem, modification of the kernel source files ( in C ) will be the key to adding new functionality.