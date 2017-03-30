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

### Folder Structure
Initially the Volume folder was copied in its entirety and all instances of Volume was changed to Accessibility. This folder was chosen as it was the simplest tool to understand and modify. 

*Folder Structure*
```
Accessibility ---+--------Accessibility----------------------+--144x32_POP1.rgf
                 +--------144x32_POP1.bmp                    +--Accessibility.rbf
                 +--------AccessibilityIcon.bmp              +--icon.rgf
                 +--------Accessibility.lms                  
                 +--------Makefile
```