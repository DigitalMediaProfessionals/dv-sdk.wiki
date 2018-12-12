AI FPGA モジュールのためのUbuntu はブート可能なSD カードイメージとして配布されています。
ここではブート可能なSD カードをそのイメージから作成する方法を紹介します。

## Windows 上で
1. [Win32 Disk Imager](https://sourceforge.net/projects/win32diskimager/) をインストールしてください。
2. イメージファイルを[7-zip](https://www.7-zip.org/) か[WinRAR](https://www.rarlab.com/) で解凍してください。
3. Win32 Disk Imager を使ってSD カードに解凍したイメージを書き込んでください。

## Linux 上で
SD カードをホストPC に挿入して、次のコマンドを実行してください。
```console
$ gzip -dc <SD card image> | sudo dd of=/dev/mmcblk0 bs=8388608 oflag=direct iflag=fullblock
```
