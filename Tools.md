# Adding New Tools
Adding new functionalities in the tool section requires several modifications:
Initially in the ```~/projects/lms2012/lmssrc``` directory. The Makefile present must be modified to include a new component, this component is added to the list in the SUBDIRS variable.
```
SUBDIRS = Bluetooth Brick+Datalog Brick+Info Brick+Program IR+Control \
          Motor+Control Port+View Sleep Volume WiFi ui c_ui Accessibility
````
In this case the Tool "Accessibility" has been added to the makefile. It is now known, but lacks resources and proper formatting.

## Set Up
Now that the Accessibility tool is known to the makefile, it's time to add the actual source files that will be compiled when ```make programs``` is invoked in the ```open_first``` directory. 

### Tool Folder Structure
Tool Folders follow this structure
```<tool>/<tool>```` Where the root directory of the ```<tool>``` contains source files and the second ```<tool>``` directory within the root directory contains the compiled source files that will be copied to the
```~/projects/lms2012/lms2012/Linux_<ARCHITECTURE>/tools/<tool>```

### Initial Tool Addition 
Initially the Volume folder was copied in its entirety and all instances of Volume was changed to Accessibility. This folder was chosen as it was the simplest tool to understand and modify. 

*The Tools' Folder Structure*
```
Accessibility ---+------Accessibility-----------------+--144x32_POP1.rgf
                 +------144x32_POP1.bmp               +--Accessibility.rbf
                 +------AccessibilityIcon.bmp         +--icon.rgf
                 +------Accessibility.lms                  
                 +------Makefile
```
Example paths
```
~/projects/lms2012/lmssrc/Accessibility/Accessibility/Accessibility.rbf

~/projects/lms2012/lmssrc/Accessibility/Makefile
```
Before successful building of this new program can be done, the following directories must be created:
```
~/projects/lms2012/lms2012/Linux_AM1808/tools/Accessibility
~/projects/lms2012/lms2012/Linux_X86/tools/Accessibility
```
More generally
```
~/projects/lms2012/lms2012/Linux_AM1808/tools/<new_tool>
~/projects/lms2012/lms2012/Linux_X86/tools/<new_tool>
```
These directories correspond to the tools output, for specific architectures. 

### The Tools' Makefile
Located within the tools directory their will be Makefile that handles resources, the modified Makefile for Accessibility looks like this:
```
APP = Accessibility
APP_PATH = tools

PROGRAMS = Accessibility
ICON = AccessibilityIcon
GRAPHICS = 144x32_POP1

include ../rules.mk
```

#### APP
The APP variable shall contain the Tools name and nothing else.

#### APP_PATH
This path specifies the install location in ```~/projects/lms2012/lms2012/Linux_<Arch>/<APP_PATH>```.
Since this variable is set as tools, the Accessibility tool will be installed in ```~/projects/lms2012/lms2012/Linux_<Arch>/tools```.

#### PROGRAMS
This variable specifies the tools source programs, in this case it is set to Accessibility. There is no need to add file extensions as the make rules link the file name to the correct extension.

#### ICON
This variable specifies the icon associated with the tool that will be displayed in the tool selection UI menu.

#### GRAPHICS
Any graphics used in the program must be specified here. 

#### SOUNDS
If this variable exists, this will provide sources for sounds used in the tools program file. 

## Build It
Once the setup is complete the program is ready to be built. Invoke the make file in the ```open_first``` directory to build the newly added program. Once completely, build the lms2012 VM program.
```
cd ~/projects/lms2012/open_first
make programs
make lms2012
```
Once these steps are complete run the update_sdcard shell.
```
./update_sdcard.sh
```

Boot up and verify that the the new tool is added to the tool menu of the UI.

### To-Do
Scalability Implementation:
- [ ] Modify Accessibility tool to determine text scale ( which is really a predefined font size ).
- [ ] Modify UI.lms to convert UI_DRAW(SELECT_FONT, # ) calls to UI_DRAW(SELECT_FONT, *var* ) where *var* is a variable that is modifiable via the Accessibility tool.

Pros:
1. Slight modification to modules, all others should be solely on the Virtual Machine bytecode files.
2. Easier to implement

Cons:
1. Modification of modules/kernel to included 'scaled fonts', see [d_lcd.c moddification][1].
2. Possible corruption of existing UI since all text locations are static.

UI Switch Implementation:
- [ ] Modify Accessibility tool to switch to a different UI.

Pros:
1. Custom UI to meet exact accessibility goals.
2. Enhance UX, will not need to redesign back-end ( schedulers, interrupts, etc ), only routines that involve UI will require modification.

Cons:
1. Extremely high overhead: custom graphics, fonts, and bytecode programs must be created exclusively for the project.
2. May possibly need new UI commands, which require modification of system modules and possibly the kernel. 



[1]:https://github.com/RITAccess/EV3_accessibility/wiki/Font-Modifications#modifying-d_lcdc
