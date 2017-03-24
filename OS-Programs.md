# OS Program
Programs are sourced from the ```~/projects/lms2012/lmssrc``` directory. These files consist of programs directly invoked by the OS, ie if you see it in the UI, odds are they come from this directory.

This directory consists of multiple sub directories that contain the raw files that are compiled, assembled into bytecode, or converted into image stream files.

# UI
During observation I've noted that the ui.c file ( that handles OS GUI ) is located in the UI folder. It is here I believe modification to the UI can begin. As this c file contains the the structure and flow of the UI rather than being purely an API file. 

# Tools
The raw files for Tools are also located in this directory and will be added and/or modified. 