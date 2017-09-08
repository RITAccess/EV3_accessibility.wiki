**Mods** This portion modifies ```c_ui.c``` & ```c_ui.h```
## UI Browsers
With the larger text injected and implemented in the browser display, longer sentences will be cut off when displayed. With the browser as is, currently 6 characters can be displayed. In order to provide a better user experience and to convey the necessary information modifications to the browser display must be made to display the entirety of the string. The goal is to implement frame printing ( segments of the text are displayed, then after a brief pause the next segment is printed ), and once that is working implement a smooth marquee type of text display.

## UiInstance.Browser
After some careful examination and widening my scope of observation, I have noticed that the structure ```UiInstance.Browser``` is used to store specific information about the browser. The browser function in the ```c_ui.c``` source code copies an instantiation of the UiInstance.Browser structure. Perhaps the UiInstance.Browser can be modified to include a counter value that increments at each frame refresh, to provide a means of incrementing through a display string.

## c_ui.h
Silly of me! I forgot to check the header file. The header file for the UI contains the structure that handles the Browser structure.
```
#define   TEXTSIZE      24

typedef   struct
{
  DATA16  ScreenStartX;
  DATA16  ScreenStartY;
  DATA16  ScreenWidth;
  DATA16  ScreenHeight;
  DATA16  CharWidth;
  DATA16  CharHeight;
  DATA16  LineSpace;
  DATA16  LineHeight;
  DATA16  IconWidth;
  DATA16  IconHeight;
  DATA16  IconStartX;
  DATA16  IconStartY;
  DATA16  TextStartX;
  DATA16  TextStartY;
  DATA16  SelectStartX;
  DATA16  SelectStartY;
  DATA16  SelectWidth;
  DATA16  SelectHeight;
  DATA16  ScrollStartX;
  DATA16  ScrollStartY;
  DATA16  ScrollWidth;
  DATA16  ScrollHeight;
  DATA16  NobHeight;
  DATA16  ScrollSpan;

  DATA16  Chars;
  DATA16  Lines;

  HANDLER hFolders;
  HANDLER hFiles;
  PRGID   PrgId;
  OBJID   ObjId;

  DATA16  OldFiles;
  DATA16  Folders;                      // Number of folders [0..DIR_DEEPT]
  DATA16  OpenFolder;                   // Folder number open (0 = none) [0..DIR_DEEPT]
  DATA16  Files;                        // Number of files in open folder [0..DIR_DEEPT]
  DATA16  ItemStart;                    // Item number at top of list (shown)
  DATA16  ItemPointer;                  // Item list pointer - folder or file

  DATA8   NeedUpdate;                   // Flag set if returning without closing browser

#ifndef DISABLE_SDCARD_SUPPORT
  DATA8   Sdcard;
#endif

#ifndef DISABLE_USBSTICK_SUPPORT
  DATA8   Usbstick;
#endif

  DATA8   TopFolder[MAX_FILENAME_SIZE];
  DATA8   SubFolder[MAX_FILENAME_SIZE];
  DATA8   FullPath[MAX_FILENAME_SIZE];
  DATA8   Filename[MAX_FILENAME_SIZE];
  DATA8   Text[TEXTSIZE];
}
BROWSER;

```
This file can be modified to include a variable to increment, and any other additional variables required to store the create the scrolling text illusion. 

## First Implementation for Text Scrolling for Selected Text
Since we know that only one item can be highlighted for selection, we can store enough information to provide for the coverage of this one instantiation. 
### Additions
```
  DATA16   ScrollOffset;             // The 'counter', utilized to start the text printout at the given start.
  DATA16   SelectLength;             // The length of the currently selected 
  DATA8    SelectText[MAX_FILENAME_SIZE];    // The value of the selected text, to determine states of counter.
  DATA16   DeltaT;                    // Storage that increments continuously, divided by constant (500?) to 
                                     //    Determing the ScrollOffset.
  DATA8    Reverse;                  // Flag to increment back to beginning, once end has been reached.
```

## Scrolling Implementation
### First Results
Unfortunately all implementations are at the mercy of the physical hardware, even by invoking the LCD update driver function. Another unexpected issue that arose was the apparent truncation of filenames. If the filename extended past the draw-able screen, the string was truncated and amended with NULLS somewhere during normal program operation. If the string was ```BrkPrograms```, the text will be drawn ```BrkProg...```, and on selection the new text would be drawn ```rkPro......```.

In order to provide the necessary functionality, I feel more modification to the overall design of the UI would have to be made. Perhaps one single file can be displayed on screen, with any text overflow written underneath. 

### Second Implementation for Scrolling Text
After a lot of sleuthing, I believe I can implement the scrolling text by basically forcing an endless loop and implementing available hardware interrupts to break the loop once the user decides to select another item in the browser. However, this would mean that once the browser gets to the "selected" item the system will freeze and not continue until the user has signaled. I have to find a way to iterate through the selected files at least once so that they remain on screen until user input. Perhaps I can utilize the browser instance to create a flag that is triggered upon first run through of the display. 

### Results for Scrolling Implementation
After numerous tries it would seem that implementing a marquee style of presenting text is not feasible given the current structure of the entire operating system and my current capabilities.

## Popup Implementation
After talking with Dr. Ludi we concluded that the next best step was to utilize the built in pop up functionality to possibly display more information of the users selection. On user selection the system notification will pop up ```cUiNotification``` or possibly ```cUiQuestion```, displaying the selection's text in entirety and allowing for confirmation of selection and other possible actions. 

### First Attempt
There is a portion in c_ui within the function ```cUiBrowser``` specified as controller ```CTRL``` which I believe may have some insight on possible flow of the program once user selects an item. I believe I have found the portion in ```cUiBrowser``` that handles the actual selection in the browser. A simple search for ```    // Browser -> User Selects item: Handler portion```

#### Information for Question and Notifications
Within the firmware developer kit provided by lego, some generalized capabilities of the systems functions can be found ( op codes available ). 
````
NOTIFICATION= 0x0B
Arguments
- (DATA8) Color –Specify either black or white, [0: White, 1: Black]
- (Data16) X0 –Specify X start point, [0 -177]
- (Data16) Y0 –Specify Y start point, [0 -127]
- (Data8) ICON1–First icon(Data8) ICON2–Second icon
- (Data8) ICON3–Third icon(Data8) STRING –First character in notification string
- (Data8) *STATE –State, 0 = INIT
Description
Enable displaying multiple notification options to the 

QUESTION= 0x0C
Arguments
- (DATA8) Color –Specify either black or white, [0: White, 1: Black]
- (Data16) X0 –Specify X start point, [0 -177]
- (Data16) Y0 –Specify Y start point, [0 -127]
- (Data8) ICON1–First icon
- (Data8) ICON2 –Second icon
- (Data8) STRING –First character in question string
- (Data8) *STATE –State, 0 = No, 1 = OK

Return
- (Data8) OK –Answer, 0 = No, 1 = OK, -1 = SKIP
Description
Enable displaying question to the user and returning the users selection.
```
Based off the description of Question, it would seem that this function should be used for displaying and prompting for the user.  

### Correction!
It would seem that I can implement popup capabilities by modifying the UI.lms file using the necessary bytecodes. Information for applicable icons can be found in ```bytecodes.h```.