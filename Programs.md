# Programs
Programs are sourced from the ```~/projects/lms2012/lmssrc``` directory. These files consist of programs directly invoked by the OS, ie if you see it in the UI, odds are they come from this directory.

This directory consists of multiple sub directories that contain the raw files that are compiled, assembled into bytecode, or converted into image stream files.

# UI
The source for the UI handling is located in the file ```~/projects/lms2012/lmssrc/ui/ui.lms```. According to the makefile, the file will be assemblied into bytecode and the finished assembly is stored into ```~/projects/lms2012/lmmsrc/ui/ui```. When ```make programs``` is invoked in the ```open_first``` directory, these files will be assembled and copied to the ```~/projects/lms2012/lms2012/Linux_AM1808``` in their respective directories so that when ```make lms2012``` is invoked these new modifications will be added reflected in the program.

# Tools
The raw files for Tools are also located in this directory and will be added and/or modified. 