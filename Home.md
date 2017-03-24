#Welcome to the EVA wiki!
This project is intended provide additional functionality to the existing lego firmware by adding to the UI modules and developing for a more friendly UI experience.

### Getting Started
The following libraries are included within the repository, their sources listed below if redownloading is required:

1.[DaVinci PSP Software Development Kit (SDK) 03.20][1] this kit was initially downloaded via registration with TI at the URL listed above. 

2.Code Sourcery Lite for ARM version 2009q1-203 is required for cross compilation of all components. There seems to be a repository, more information can be found [here][2]. Currently the resources necessary were found via utilizing the mindboards EV3sources repository.

3.Several linux command line tools are also required, notably: 

* mkimage program from u-boot-tools package to compile kernel.

* The convert program from imagemagick package.

* All other programs will be installed via the setEnvironment script included in the root directory.

4.The original LMS2012 firmware was downloaded directly from LEGO.

* The archive was extracted, then mounted ( it is a file system ) and the files were copied from the FS source.


[1]:http://software-dl.ti.com/dsps/dsps_public_sw/psp/LinuxPSP/DaVinci_03_20/03_20_00_13/index_FDS.html
[2]:https://sourcery.mentor.com/GNUToolchain/package4571/public/arm-none-linux-gnueabi/arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
