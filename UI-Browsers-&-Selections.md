**Tip** This portion modifies ```c_ui.c```
## UI Browsers
With the larger text injected and implemented in the browser display, longer sentences will be cut off when displayed. With the browser as is, currently 6 characters can be displayed. In order to provide a better user experience and to convey the necessary information modifications to the browser display must be made to display the entirety of the string. The goal is to implement frame printing ( segments of the text are displayed, then after a brief pause the next segment is printed ), and once that is working implement a smooth marquee type of text display.

## UiInstance.Browser
After some careful examination and widening my scope of observation, I have noticed that the structure ```UiInstance.Browser``` is used to store specific information about the browser. The browser function in the ```c_ui.c``` source code copies an instantiation of the UiInstance.Browser structure. Perhaps the UiInstance.Browser can be modified to include a counter value that increments at each frame refresh, to provide a means of incrementing through a display string.

## c_ui.h
Silly of me! I forgot to check the header file.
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

