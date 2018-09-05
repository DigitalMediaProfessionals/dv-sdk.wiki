# TODO

### Below is from original manual, please edit it.
The last step is to copy all the files to a SD card. One needs to copy the files from the `SDCard` folder
(provided with the package) and all other files required to run the application:  
1. Boot.bin (ZC706) or ghrd_10as066n2.core.rbf and ghrd_10as066n2.periph.rbf (Arria10): First
level boot and bit image of DV700 core. **This file(s) must be placed at the root of the SD card**
2. Program.bin: CONV module firmware that will be loaded when the application is executed
3. CaffeGoogLeNet: The compiled application
4. CaffeGoogLeNet_weights.bin: The packed network weights (output of the conversion tool)
5. Other files related to application: the background image, the test images etc...
6. Other files related to FPGA environment: kernels, bit image etc... and that should be placed at
the root of the SD card, as Boot.bin.

Using the SD card with all the above files, FGPA can be booted. After boot, simply go to the
directory where the application is and run it. Typically, the SD card is accessible from the `/media/card` folder

If a username/password is prompted after boot, use root/root to login.
