# Modules
Modules provide 'OS services and abstractions' on the Lego motherboard. These files are located at 
```~/projects/d_*```
These files, mainly the files with the prefix 'd_' contain device drivers ( hence d_ ).

### Important
No modification should be done on these files as these drivers contain the basic functionality of the hardware components on the board. Although there is a file labeled 'd_ui', briefly glancing over the file indicate some kind of frame buffer handling ( timers and memory maps and whatknot ) I don't know I've never personally worked with frame buffering, but I know enough to possibly guess what the file handles. 