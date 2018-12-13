If one does not set up an internet connection for the AI FPGA module (referred to as *MODULE*), one can still install the latest image with SD card.

To install the latest image with SD card, do the following steps:

1. Download the latest SDK SD card image from DMP server:   
   https://zia-download.dmprof.com/images/zia-c3-sd-ubu1804-latest.img.gz   
   You will need to authenticate with username/password from DMP.  

   (* One can download the checksum files to check the integrity of the image file.  
   https://zia-download.dmprof.com/images/checksums.md5  
   https://zia-download.dmprof.com/images/checksums.sha1  
   https://zia-download.dmprof.com/images/checksums.sha256 )

2. Write the SD card image to a SD card with at least 8GB capacity.
   Here are the steps for host PC using Windows or Linux system:
    ### From Windows
    1. Please install [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).
    2. Decompress the image file with [7-zip](https://www.7-zip.org/) or [WinRAR](https://www.rarlab.com/).
    3. Write the decompressed image to a SD card.

    ### From Linux
    Insert the SD Card to the host PC and use the following command:
    ```console
    $ gzip -dc <SD card image> | sudo dd of=/dev/mmcblk0 bs=8M oflag=direct iflag=fullblock
    ```

3. Adjust the dip switch to boot from SD card, as the following image shows:  
   ![dip switch](img/dip_switch.jpg)  
   The leftmost 3 dip switch should be down, up, down to set the MODULE to boot from SD card.

4. Switch on the MODULE, it will run some one-time scripts to initialize the environment, then it will automatically reboot.

5. After the MODULE rebooted, login to the system. (The username/password is ubuntu/ubuntu).  
   Then use the following command to install the SDK to the built-in eMMC storage.  
   **NOTE**: this step will overwrite the entire eMMC storage so be sure to backup any important data before this step.
    ```console
    $ cd install_to_emmc
    $ sudo su
    [sudo] password for ubuntu:<enter ubuntu here>
    ```
    There are two options for the `install_to_emmc.sh` script:
    * `--same` will copy current SD card content to eMMC including ssh host keys, `/etc/hostname` and `/etc/hosts`.
    * `--new` will copy current SD card content to eMMC and generate new ssh host keys, set hostname to `zia-c3-<last_3_digits_of_MAC_address>` and update `/etc/hosts` accordingly.
    
    Usually, if you have one MODULE, then use `--same` option. If you want to set up several MODULEs using the same SD card contents, then use `--new` option.
    ```console
    # ./install_to_emmc.sh --same
    <enter y if asked whether to overwrite the eMMC>
    ```

6. Switch off the MODULE, then adjust the dip switch again to set the MODULE to boot from eMMC.  
   This time, the leftmost 3 dip switch should be up, down, down.

7. Switch on the MODULE, and it will boot from eMMC.