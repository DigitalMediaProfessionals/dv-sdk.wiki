The Ubuntu environment for AI FPGA module is distributed as a boot-able SD card image.
Here is how to create a boot-able SD card from the image.

## From Windows
1. Please install [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).
2. Decompress the image file with [7-zip](https://www.7-zip.org/) or [WinRAR](https://www.rarlab.com/).
3. Write the decompressed image to a SD card.

## From Linux
Insert the SD Card to the host PC and use the following command:
```console
$ gzip -dc <SD card image> | sudo dd of=/dev/mmcblk0 bs=8388608 oflag=direct iflag=fullblock
```
