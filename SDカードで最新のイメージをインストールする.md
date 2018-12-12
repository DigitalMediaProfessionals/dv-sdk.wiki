AI FPGAモジュールをインターネット接続していなくでも、SDカードで最新のイメージをインストールできます。

SDカードで最新のイメージをインストールする手順は以下になります:

1. DMPサーバーから最新のSDカードをダウンロードしてください:   
   https://zia-download.dmprof.com/images/zia-c3-sd-ubu1804-latest.img.gz   
   認証はDMPから取得したユーザー名とパスワードを使ってください。  

   (* ダウンロードしたイメージファイルの破損チェックは以下のチェックサムファイルを使ってください。  
   https://zia-download.dmprof.com/images/checksums.md5  
   https://zia-download.dmprof.com/images/checksums.sha1  
   https://zia-download.dmprof.com/images/checksums.sha256 )

2. 容量が4ギガバイト以上のマイクロSDカードを準備して、イメージファイルをSDカードに書き込んでください。  
   下記はそれぞれホストパソコンがWindowsシステムとLinuxシステムの手順になります:  
    ### Windowsシステム
    1. [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/)をインストールしてください。
    2. [7-zip](https://www.7-zip.org/)あるいは[WinRAR](https://www.rarlab.com/)を使って圧縮ファイルを解凍してください。
    3. 最初のステップでインストールしたツールでイメージファイルをSDカードに書き込んでください。

    ### Linuxシステム
    SDカードをホストPCに差し込んで以下の命令を実行してください::
    ```console
    $ gzip -dc <SD card image> | sudo dd of=/dev/mmcblk0 bs=8388608 oflag=direct iflag=fullblock
    ```

3. モジュールボードのディップスイッチを調整して、SDカードからブートするように設定してください。下記写真のように:  
   ![dip switch](img/dip_switch.jpg)  
   左から三つのスイッチは順番に下、上、下になるように設定してください。

4. 電源をいれてください。最初の一回目はいろいろの環境初期化スクリプトを実行してから自動的に再起動します。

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