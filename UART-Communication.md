## Wiring
In order to build the UART communication cable, pins 3 ( ground- red wire ), 5 ( UART RX - Yellow Wire ), and 6 ( UART TX - blue wire ) are wired to their corresponding pins on the CP2102 converter module. 

## Modification of LMS2012.h
Since the source code used did not enable the UART interface by default, a few key definitions were modified to provide for the functionality.
```
//#define   DEBUG                         //!< When defined debug messages is output on standard I/O (d_uart is different)

#define   TERMINAL_ENABLED      1       //!< DEBUG terminal enabled (0 = disabled, 1 = enabled)
#define   DEBUG_UART            0       //!< UART used for debug (0 = port1, 1 = port2, ... 4 = none)
```
Above, TERMINAL_ENABLED was set to 1, and DEBUG_UART was set to 0 ( to utilize port 1 ). If DEBUG is enabled, errors are found during compilation in the sources for the LMS2012 program caused by errors in ```project/lms2012/c_com/source/c_bt.c```. 
Debugging definitions for C_UI and D_UI were also enabled in hopes of allowing printing of moddifications to the UI, however this has not been fruitful.

## Debugging
Corrections have been made to the necessary files ( simply bad scope, or defined variables oddly enough). Now the LMS2012 program can be compiled with DEBUG enabled.

### ISSUE SOLVED
Since DEBUG cannot be defined without errors to the compilation of the LMS2012 program, I will have to find a way to solve these errors in order to provide the debugging capability necessary for future development. Once this issue has been solved, development of the current UX functionality can continue.
#### Update
Errors during compilation were the result of undefined variables in ```#ifdef``` statements that were enabled during debug. Variables were either initialized or commented out depending on their implementation in later debug statements. 
