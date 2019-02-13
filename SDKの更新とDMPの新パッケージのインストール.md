AI FPGA モジュールがインターネットに接続している場合はSDK の更新とDMP の新パッケージのインストールを簡単にできます。

## SDK の更新

SDK はGitHub 上ですべてオープンソースで公開されています。
SDK のソースを更新したい場合は以下のコマンドを実行してください。
```console
$ cd dv-sdk
$ git checkout master --recurse-submodules
$ git pull --recurse-submodules
```

## DMP パッケージの更新と新DMP パッケージのインストール

DMP はAPT リポジトリを設置しています。
ドライバ、ファームウェア、あるいは他のカーネルソースなどの新パッケージはUbuntu のapt コマンドからインストールできます。
ただしAPT をDMP のリポジトリを使うように設定する必要があります。

下記の手順でAPT にDMP のリポジトリを設定します。

1. ログイン情報のAPT コンフィグファイルを作ります。
    ```console
    $ sudo touch /etc/apt/auth.conf
    $ sudo chmod 0600 /etc/apt/auth.conf
    $ echo "machine zia-download.dmprof.com login <user> password <password>" | sudo tee -a /etc/apt/auth.conf
    ```
    上記のコマンドにはDMP から取得したユーザー名とパスワードをいれてください。
 
2. DMP のリポジトリをソースリストに追加。
    ```console
    $ echo "deb https://zia-download.dmprof.com/apt/ubu1804/ /" | sudo tee -a /etc/apt/sources.list.d/dmp.list
    ```
3. APT パッケージリストを更新。
    ```console
    $ sudo apt update
    ```

DMP リポジトリの設定完了後、DMP が提供するパッケージを他のUbuntu パッケージと同じように更新やインストールできます。  
例えば、`sudo apt upgrade`はDMP パッケージを含めたすべてのインストールされているパッケージを最新バージョンに更新します。
`sudo apt install <package name>`は新しいDMP パッケージをインストールできます。

## ファームウェアの手動更新
ファームウェアを手動で更新するには、ファームウェアファイルをブートパーティションに置きます。
デフォルトではブートパーティションは`/media/card/` にマウントされていますので、ファームウェアファイルを`/media/card` の下に置いてください。

`/media/card/` にブートパーティションがマウントされておらず、何もファイルがない場合には、下記のコマンドでパーティションをマウントしてください。
- SD ブートの場合：`$ mount /dev/mmcblk1p1 /media/card/`
- eMMC ブートの場合：`$ mount /dev/mmcblk0p1 /media/card/`

## DMP が提供するパッケージ

| パッケージ | 説明 |
|:------- |:----------- |
| zia-driver-c3 | ZIA C3 AI FPGA モジュールのドライバパッケージ |
| zia-driver-c2 | ZIA C2 AI FPGA モジュールのドライバパッケージ |
| zia-firmware-c3-emmc-100mhz | ZIA C3 AI FPGA モジュールの eMMC から起動時のファームウェア |
| zia-firmware-c3-sd-100mhz | ZIA C3 AI FPGA モジュールの SD カードから起動時のファームウェア |
| zia-firmware-c2-sd-90mhz | ZIA C2 AI FPGA モジュールのファームウェア |
| zia-kernel-source-c3 | ZIA C3 AI FPGA モジュールのカーネルソースのパッケージ |
| zia-kernel-source-c2 | ZIA C2 AI FPGA モジュールのカーネルソースのパッケージ |

例：`sudo apt install zia-kernel-source-c3`はカーネルソースを`/home/ubuntu/kernel/`にインストールします。
カーネルソースはカーネルドライバーをビルドするとき必要になります。