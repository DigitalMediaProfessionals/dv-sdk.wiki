# FAQ リスト
1. [どのようにシステムにログインしますか(ユーザ名・パスワード)？](#どのようにシステムにログインしますかユーザ名パスワード)
2. [ホストPC 上でアプリケーションやドライバをクロスコンパイルできますか？](#ホストpc-上でアプリケーションやドライバをクロスコンパイルできますか)
3. [AI プロセッサは入出力バッファにどのようなレイアウトを使いますか？](#ai-プロセッサは入出力バッファにどのようなレイアウトを使いますか)
4. [ネットワーク変換ツールを実行したら ModuleNotFoundError: No module named 'google' のメッセージが表示されました。](#ネットワーク変換ツールを実行したら-modulenotfounderror-no-module-named-google-のメッセージが表示されました)
5. [AI プロセッサの動作周波数を変更したいです](#ai-プロセッサの動作周波数を変更したいです)
6. [温度はどうやって取得しますか？](#温度はどうやって取得しますか)
7. [電力はどうやって取得しますか](#電力はどうやって取得しますか)
8. [OpenCV を使って描画できますか？ / 他の描画API は使えますか？ / X window を使いたい](#opencv-を使って描画できますか--他の描画api-は使えますか--x-window-を使いたい)
9. [TensorFlow のサポートについて](#tensorflow-のサポートについて)
10. [どうやって自分でカーネルをビルドしますか？](#どうやって自分でカーネルをビルドしますか)

## どのようにシステムにログインしますか(ユーザ名・パスワード)？
デフォルトユーザ名: `ubuntu`
デフォルトパスワード: `ubuntu`

## ホストPC 上でアプリケーションやドライバをクロスコンパイルできますか？
可能です。詳細は[この節](アプリケーションのビルド#クロスコンパイル) をご覧ください。  
**注: DMP はクロスコンパイルツールでのビルドをサポートしていません。**

## AI プロセッサは入出力バッファにどのようなレイアウトを使いますか？
畳み込みブロックにはDWHC レイアウトが使われます。
全結合ブロックには一次元配列が使われます。
詳しくは[ネットワークの入出力レイアウト](ネットワークの入出力レイアウト) をご覧ください。

## ネットワーク変換ツールを実行したら ModuleNotFoundError: No module named 'google' のメッセージが表示されました。
ネットワーク変換ツールが必要の数個のパッケージがインストールされていませんでした。ボードがインターネットに接続できるなら下記のコマンドで必要のパッケージをインストールできます：
```console
$ sudo apt install python3-protobuf python3-h5py python3-jinja2
```
ボードがインターネットに接続できない場合は[このページ](SDカードで最新のイメージをインストールする)の手順を従ってSDKイメージを最新版に更新してください。


## AI プロセッサの動作周波数を変更したいです
ZIA C3 におけるzia-firmware-c3-emmc/zia-firmware-c3-sd のバージョン7.1.20190410 では、[dv-sdk のset_ai_freq.sh スクリプト](https://github.com/DigitalMediaProfessionals/dv-sdk/blob/master/utils/scripts/set_ai_freq.sh) で動作周波数を変更できます。\<freq\> には希望の動作周波数(MHz) をお入れください。

```console
$ cd dv-sdk/utils/scripts
$ bash set_ai_freq.sh <freq>
```

なお、動作周波数を100 MHz より上げる場合には、熱対策のため[FAN 取付方法](file/ZIAC3_HowToAttach_FAN.pdf)を参考にしてFAN を取り付けてください。

## 温度はどうやって取得しますか？
ZIA C3 では、[温度センサのカーネルモジュール](https://github.com/DigitalMediaProfessionals/dv-sdk/tree/master/utils/temp_sensor/c3_kernel_mod) を`make && sudo insmod zia_c3_temp_mon.ko` でビルド・インストールして、[温度取得スクリプト](https://github.com/DigitalMediaProfessionals/dv-sdk/blob/master/utils/scripts/show_temp.sh) を実行してください。各電源ドメインの説明については[Xilinx Documentation ug1085 - Zynq UltraScale+ Device Technical Reference Manual](https://www.xilinx.com/support/documentation/user_guides/ug1085-zynq-ultrascale-trm.pdf#G3.404385) をご参照ください。

ZIA C2 では、[温度センサのカーネルモジュール](https://github.com/DigitalMediaProfessionals/dv-sdk/tree/master/utils/temp_sensor/c2_kernel_mod) を`make && sudo insmod zia_c2_temp_mon.ko` でビルド・インストールして、`cat /sys/class/hwmon/hwmon1/temp1_input` で温度を取得できます。

## 電力はどうやって取得しますか？
`lm-sensors` をご利用ください。

## OpenCV を使って描画できますか？ / 他の描画API は使えますか？ / X window を使いたい
描画のオーバーヘッドを減らすために、DV SDK のデモアプリケーションはAGG という描画ライブラリで直接フレームバッファーに描画します。でも他の描画フレームワーク、たとえばOpenCV、Qt やGTK も使えます。それらのフレームワークはX server に接続するのでまずX window をインストールしてください。下記のコマンドでX window とlightdm というウインドーマネージャーをインストールできます。
```console
$ sudo apt-get update
$ sudo apt-get install lightdm
$ sudo apt-get install xubuntu-desktop
```
そして下記のコマンドでX window のGUI を立ち上げます。
```console
$ sudo mv /dev/dri /dev/dri.bak
$ sudo service lightdm start
```
最初のコマンドはXilinx DRI のドライバ問題を回避するためのコマンドです。この二つのコマンドはAI モジュールが再起動したらもう一度実行してください。

もし起動時に自動的にGUI を立ち上げたい場合、下記のステップを実行したら再起動してくだい。
1. `/lib/systemd/system/lightdm.service`のファイルを編集します。
    ```console
    $ sudo nano /lib/systemd/system/lightdm.service
    ```
    下記の行を`ExecStart=/usr/sbin/lightdm`の行の前に追加してください。
    ```console
    ExecStartPre=/bin/bash -c 'if [ -d "/dev/dri" ]; then mv /dev/dri /dev/dri.bak; fi'
    ```
2. 下記のコマンドで起動時の動作モードをGUI に変更します。
    ```console
    $ sudo systemctl set-default graphical.target
    ```
    (元の文字モードに戻したい場合は下記のコマンドです。)
    ```console
    $ sudo systemctl set-default multi-user.target
    ```

X window のGUI を立ち上げできたら、ユーザーの好きのフレームワークを各自にインストール、実行すれば自由にそれらのフレームワークを使って描画アプリを作れます。

## TensorFlow のサポートについて
[TensorFlow-サポート](TensorFlow-サポート)のページを参照してください。

## どうやって自分でカーネルをビルドしますか？
以下の手順はAI FPGA モジュール上のビルド手順になります。ホストPC からクロスコンパイルも可能ですが、ここでは詳しく記述しません。
1. まずは[SDKの更新とDMPの新パッケージのインストール](SDKの更新とDMPの新パッケージのインストール)のページを参照して`zia-kernel-source-c3`のパッケージをインストールしてください。その後現在のディレクトリを`~/kernel/source/`に変更してください。
2. (必要があれば)ビルドする前にカーネルのコンフィグを変更します。
    ```console
    $ make menuconfig
    ```
3. カーネルイメージをビルドします。
    ```console
    $ make Image.gz
    ```
4. [image.its](file/image.its) ファイルをダウンロードして、カーネルのルートディレクトリに置いてください。そして下記のコマンドでブート用の`image.ub` イメージファイルを作ります。
    ```console
    $ mkimage -f image.its image.ub
    ```
    `mkimage` のツールは`u-boot-tools` のAPT パッケージをインストールすれば取得できます。
5. `image.ub` を`/media/card/` にコピーして、AI FPGA モジュールを再起動すると新しいカーネルイメージを使用できます。