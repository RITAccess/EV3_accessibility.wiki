# Getting Started
Special thanks to Mindboards for hosting the official EV3 sources from Lego ( openly modified and updated ).
More information about the Mindboards EV3 sources can be found [here][1]
1. Code Sourcery Lite for ARM version 2009q1-203 is required for cross compilation of all components.The Lego Sources have the location for this hard coded, so don't install it anywhere else. The archive can be found [here][2]. 
```
wget https://sourcery.mentor.com/GNUToolchain/package4571/public/arm-none-linux-gnueabi/arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
mkdir -p ~/CodeSourcery/Sourcery_G++_Lite &&
tar -C ~/CodeSourcery/Sourcery_G++_Lite --strip-components=1 -xjf arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
echo 'PATH="$PATH:~/CodeSourcery/Sourcery_G++_Lite/bin"' >> ~/.profile
echo 'PATH="$PATH:~/CodeSourcery/Sourcery_G++_Lite/bin"' >> ~/.bashrc
sudo cp --symbolic-link ~/CodeSourcery/Sourcery_G++_Lite/bin/* /usr/bin/

```

2. Several linux command line tools are also required, notably: 

* mkimage program from u-boot-tools package to compile kernel.
```
sudo apt-get install u-boot-tools
```
* Imagemagick package to compile the LMS2012 program.
```
sudo apt-get install imagemagick
```
* Deoxygen to build documentation
```
sudo apt-get install doxygen
```

# Git the Code
Clone the repository  by
```
git clone git://github.com/RITAccess/EV3_accessibility.git ~/projects
```

# Link the UART Emulator
```
ln -s ~/projects/extra/linux-03.20.00.13/pru-firmware-05-31-2011-1423-v3.0/pru/firmware/bin/PRU_SUART_Emulation.bin ~/projects/extra/linux-03.20.00.13/pru-firmware-05-31-2011-1423-v3.0/PRU_SUART_Emulation.bin
```

# Building the Code
```
cd ~/projects/lms2012/open_first
make
```
This will show you a list of what can be built. It should look something like this:
```
Execute "make TARGET" where TARGET is:
 lms2012: to build the lms2012 program and its libraries
 modules: to build lms2012 kernel modules
 programs: to build bytecode programs and their data files
 kernel: to build Linux kernel
 u-boot: to build u-Boot
 doc: to build documentation
 clean: to clean everything

Add the ARCH=X86 argument to run for X86 platform (some targets
are then meaningless).
```
## Modifications and Initial Make Sequence
Intitially these steps should be made.
1. ```make u-boot```
2. ```make kernel```
3. ```make programs```
4. ```make modules```
5. ```make lms2012```
6. Upload to SDCARD 

### Uploading to SDCARD
1. First time usage use:
- ```./format_sdcard.sh```
- Then ```./update_sdcard.sh```
2. All other instances:
- Run ```./update_sdcard.sh```

 
### Modification Tips:
* When modifying booting instructions be sure to rebuild u-boot by typing ```make u-boot```.
* When modifying kernel modules, update by using ```make kernel```, if needed ```make kernel.clean```.
* When modifying the bytecode programs, use ```make programs```, if needed ```make programs.clean```.
* When modifying OS modules, be sure to ```make modules```, if needed ```make modules.clean``` .
* To finally build the overall LMS2012 program, use ```make lms2012```. 

##### Tips:
* Run ```make doc.view``` to build the docs and open them in a web browser. It has lots of useful information about the EV3 - you will definitely want to have a look!
* You can run ```make TARGET.clean``` to clean an individual target.
* In case you run in any problem that during the build process arm-none-linux-gnueabi-* files can't be found, link them to ```/usr/bin.```

[1]:https://github.com/mindboards/ev3sources
[2]:https://sourcery.mentor.com/GNUToolchain/package4571/public/arm-none-linux-gnueabi/arm-2009q1-203-arm-none-linux-gnueabi-i686-pc-linux-gnu.tar.bz2
