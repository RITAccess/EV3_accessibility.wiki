# Sources
Reviewing the source code, I have found that the two vital files needed for modification are located in the directory ```~/projects/lms2012/c_ui/source```. These files are the following:

* d_lcd.c
* c_ui.c

# Modifying d_lcd.c
In order to inject new fonts, IE fonts that are actually visible for once, modification to d_lcd.c must be made. 
The reason for this lies in the following snippet of code (lines 734 - 787 of the unmodified source) :
```
typedef   struct
{
  const   char    *pFontBits;           // Pointer to start of font bitmap
  const   DATA16  FontHeight;           // Character height (all inclusive)
  const   DATA16  FontWidth;            // Character width (all inclusive)
  const   DATA16  FontHorz;             // Number of horizontal character in font bitmap
  const   DATA8   FontFirst;            // First character supported
  const   DATA8   FontLast;             // Last character supported
}
FONTINFO;


#include  "normal_font.xbm"
#include  "small_font.xbm"
#include  "large_font.xbm"
#include  "tiny_font.xbm"


FONTINFO  FontInfo[] =
{
  [NORMAL_FONT] = {
                    .pFontBits    = (const char*)normal_font_bits,
                    .FontHeight   = 9,
                    .FontWidth    = 8,
                    .FontHorz     = 16,
                    .FontFirst    = 0x20,
                    .FontLast     = 0x7F
                  },
  [SMALL_FONT] =  {
                    .pFontBits    = (const char*)small_font_bits,
                    .FontHeight   = 8,
                    .FontWidth    = 8,
                    .FontHorz     = 16,
                    .FontFirst    = 0x20,
                    .FontLast     = 0x7F
                  },
  [LARGE_FONT] =  {
                    .pFontBits    = (const char*)large_font_bits,
                    .FontHeight   = 16,
                    .FontWidth    = 16,
                    .FontHorz     = 16,
                    .FontFirst    = 0x20,
                    .FontLast     = 0x7F
                  },
  [TINY_FONT] =   {
                    .pFontBits    = (const char*)tiny_font_bits,
                    .FontHeight   = 7,
                    .FontWidth    = 5,
                    .FontHorz     = 16,
                    .FontFirst    = 0x20,
                    .FontLast     = 0x7F
                  },

};
```

The above lines indicate a method of storing Font information, as well as already defined fonts from the manufacturer. By modifying this initial structure, it is possible to provide fonts that can be easily view-able by users with visual impairment.

## Hello World and Testing
Once modifications are made, the hello world program will be modified to include the UI_Draw function with the operand command 'select_font' :
```
vmthread MAIN
{
    UI_DRAW(FILLWINDOW,0x00,0,0)               // Clear screen 
    UI_DRAW(SELECT_FONT, # )                   // Where # will be the corresponding index value for new font
    UI_DRAW(TEXT,FG_COLOR,10,50,'hello world') // Write "hello world" at 10,50 (X,Y)
    UI_WRITE(LED,LED_ORANGE_PULSE)	       // Pulse status LEDs				 
    UI_DRAW(UPDATE)                            // Show the stuff
    UI_BUTTON(WAIT_FOR_PRESS)                  // Wait for button press
}
```

Here the addition is ```UI_DRAW(SELECT_FONT, # )``` where the number will be the corresponding index value for the new font that was injected into the d_lcd.c file. 

# c_ui.c Modifications
More about this later . . . 


### To-Do
- [ ] Inject new font sizes to allow for more flexibility in font sizes.

