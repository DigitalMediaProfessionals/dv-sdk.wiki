AI FPGAモジュールをインターネット接続していなくでも、SDカードで最新のイメージをインストールできます。

SDカードで最新のイメージをインストールする手順は以下になります:

1. DMPサーバーから最新のSDカードをダウンロードしてください:   
   https://zia-download.dmprof.com/images/zia-c3-sd-ubu1804-latest.img.gz   
   認証はDMPから取得したユーザー名とパスワードを使ってください。  

   (* One can download the checksum files to check the integrity of the image file.  
   https://zia-download.dmprof.com/images/checksums.md5  
   https://zia-download.dmprof.com/images/checksums.sha1  
   https://zia-download.dmprof.com/images/checksums.sha256 )

2. Write the SD card image to a SD card with at least 4GB capacity.  
   Here are the steps for host PC using Windows or Linux system:
    ### From Windows
    1. Please install [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/).
    2. Decompress the image file with [7-zip](https://www.7-zip.org/) or [WinRAR](https://www.rarlab.com/).
    3. Write the decompressed image to a SD card.

    ### From Linux
    Insert the SD Card to the host PC and use the following command:
    ```console
    $ gzip -dc <SD card image> | sudo dd of=/dev/mmcblk0 bs=8388608 oflag=direct iflag=fullblock
    ```

3. Adjust the dip switch to boot from SD card, as the following image shows:  
   ![dip switch](img/dip_switch.jpg)  
   The left most 3 dip switch should be down, up, down to set the board to boot from SD card.

4. Switch on the board, it will run some one time scripts to initialize the environment, then it will automatically reboot.

5. After the board rebooted, login to the system. (The username/password is ubuntu/ubuntu).  
   Then use the following command to install the SDK to the built-in eMMC storage.  
   **NOTE**: this step will overwrite the entire eMMC storage so be sure to backup any important data before this step.
    ```console
    $ cd install_to_emmc
    $ sudo su
    [sudo] password for ubuntu:<enter ubuntu here>
    $ ./install_to_emmc.sh
    <enter y if asked whether to overwrite the eMMC>
    ```

6. Switch off the board, then adjust the dip switch again to set the board to boot from eMMC.  
   This time, the left most 3 dip switch should be up, down, down.

7. Switch on the board, it will boot from eMMC and the latest SDK environment is successfully installed!