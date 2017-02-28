#Welcome to the EVA wiki!
This project is intended provide additional functionality to the existing lego firmware.
### Getting Started
The following libraries are included within the repository, their sources listed below:

1.[DaVinci PSP Software Development Kit (SDK) 03.20][1] this kit was initially downloaded via registration with TI at the URL listed above. 

2.Code Sourcery Lite for ARM version 2009q1-203 is required for cross compilation of all components. There doesn't seem to be a link to the source on the Mentor Graphics ( the developers ) site. This collection is sourced via another [developer][2].

3.Several linux command line tools are also required, notably: 

* mkimage program from u-boot-tools package to compile kernel.

* The convert program from imagemagick package.

* All other programs will be installed via the setup_env script included in the root directory.

#### Required
It is essential to run the setup_env script before attempting to operate any scripts within the lms2012 folder.
This script installs the required command line utilities, sets up DaVinci SDK and the G++ compiler needed to cross compile. 


















[1]:http://software-dl.ti.com/dsps/dsps_public_sw/psp/LinuxPSP/DaVinci_03_20/03_20_00_13/index_FDS.html
[2]:https://github.com/mindboards/ev3sources/tree/master/extra/linux-devkit