AI FPGA モジュールがインターネットに接続している場合はSDK の更新とDMP の新パッケージのインストールを簡単にできます。

## SDK の更新

SDK はGitHub 上ですべてオープンソースで公開されています。
SDK のソースを更新したい場合は以下のコマンドを実行してください。
```console
$ cd dv-sdk
$ git checkout master --recurse-submodules
$ git pull --recurse-submodules
```
### サブリポジトリの更新
サブリポジトリ内でdv-sdk リポジトリが指定するよりも新しいバージョンを利用したい場合には、サブリポジトリを更新してください。
サブリポジトリの更新には次のコマンドをご利用ください。
なお、`<sub_repo>` にはサブリポジトリのディレクトリ名を入れてください。
また、`git stash pop` が内部で実行され、ソースコードへの変更の衝突を解決する必要があります。
https://chulip.org/entry/20120831/1346381439 などを参考にしつつ解決してください。
```console
$ cat <<_EOS_ >klPMlpDvYD.sh
#!/bin/bash

cd dv-sdk/<sub_repo>
if [[ -n "\$(git status --untracked-files=no --short)" ]]; then
    $ git checkout master --recurse-submodules
    $ git pull --recurse-submodules
else
    $ git stash
    $ git checkout master --recurse-submodules
    $ git pull --recurse-submodules
    $ git stash pop
fi
_EOS_
$ bash klPMlpDvYD.sh
```

なおサブリポジトリを最新にすると、サブリポジトリとシステム内のドライバとの整合性が破壊され、アプリケーションが動作しなくなることがあります。
その場合には、各サブリポジトリのバージョンを手動で揃え、SDK 内の対応するバージョンのドライバなどをビルド・インストールしてください。
DMP は以下の手順をお勧めします。

0. ユーザードライバ（`/usr/lib/libdmpdv.so`）とカーネルドライバ(`/lib/modules/$(uname -r)/{dmp_dv.ko,dmp_fb.ko}`) のバックアップを取ってください。
1. すべてのサブリポジトリを最新に更新して、カーネルドライバ・ユーザードライバをビルド・インストールしてください。そのあとでアプリケーションが動作するか確認してください。
2. アプリケーションが動作しないなら、一度サブリポジトリをもとに戻してから、dv-sdk を最新にしてカーネルドライバ・ユーザードライバをビルド・インストールした後で、対象のサブリポジトリを最新にし、アプリケーションが動作するか確認してください。
3. それでもアプリケーションが動作しないならば、DMP に聞いてください。


なお元のバージョンに戻したいときは以下のコマンドを実行してください。
```console
$ cd dv-sdk
$ bash -c "cd application && git checkout $(git submodule status application | sed -e 's/^[ +]//' | cut -d' ' -f1)"  # application は例です。目的のサブリポジトリに応じて変更してください。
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
    上記のコマンドには`zia-downalod.dmprof.com` 用のユーザー名とパスワードをいれてください。
 
2. DMP のリポジトリをソースリストに追加。
    ```console
    $ echo "deb https://zia-download.dmprof.com/apt/ubu1804/ /" | sudo tee -a /etc/apt/sources.list.d/dmp.list
    ```
3. APT パッケージリストを更新。
    ```console
    $ sudo apt update
    ```

4. DMP が提供するパッケージの更新・インストール。
    ```console
    $ sudo apt install <package>  # インストール
    $ sudo apt upgrade  # 全パッケージの更新
    ```

### DMP が提供するパッケージ

#### ZIA C2

| パッケージ | 説明 |
|:------- |:----------- |
| zia-driver-c2 | ドライバパッケージ |
| zia-firmware-c2-sd-90mhz | ファームウェア |
| zia-kernel-source-c2 | カーネルソースのパッケージ |

##### パッケージ間の対応
各パッケージ間のバージョンは次の表のように対応しています。
同じ行に書かれたバージョンを使うことで、DV SDK が動作します。
なお、各行はリリースされた順番で並べられています。

| zia-driver-c3 | zia-firmware-c3-emmc-100mhz | zia-firmware-c3-sd-100mhz | linux-image-zia-c3 | zia-kernel-source-c3 |
|:------- |:----------- |:-|:-|:-|
|||||4.14.0.20181010|
|7.0.20190111|7.0.20190111|7.0.20190111|||
|7.0.20190215|7.0.20190215|7.0.20190215|||
||||4.14.0.20190308|4.14.0.20190308|

空のセルには対応するバージョンがありません。
他のパッケージのバージョンを決める際は、主要なパッケージのバージョンを決めたうえで、その前のバージョンより後にリリースされたパッケージをインストールしてください。
例えば`linux-image-zia-c3` のバージョン4.14.0.20190308 を利用したい場合には、`zia-firmware-c3-sd-100mhz` のバージョン7.0.20190111 か7.0.20190215 がご利用いただけます。


#### ZIA C3

| パッケージ | 説明 |
|:------- |:----------- |
| zia-driver-c3 | ドライバパッケージ |
| zia-firmware-c3-emmc-100mhz | eMMC から起動時のファームウェア |
| zia-firmware-c3-sd-100mhz | SD カードから起動時のファームウェア |
| linux-image-zia-c3 | Linux イメージとデバイスツリー |
| zia-kernel-source-c3 | カーネルソースのパッケージ |

##### パッケージ間の対応
各パッケージ間のバージョンは次の表のように対応しています。
同じ行に書かれたバージョンを使うことで、DV SDK が動作します。
なお、各行はリリースされた順番で並べられています。

| zia-driver-c3 | zia-firmware-c3-emmc-100mhz | zia-firmware-c3-sd-100mhz | linux-image-zia-c3 | zia-kernel-source-c3 |
|:------- |:----------- |:-|:-|:-|
|||||4.14.0.20181010|
|7.0.20190111|7.0.20190111|7.0.20190111|||
|7.0.20190215|7.0.20190215|7.0.20190215|||
||||4.14.0.20190308|4.14.0.20190308|

空のセルには対応するバージョンがありません。
各パッケージでは、主要なパッケージのバージョン(**A**)を決めた上で、**A** の直前のバージョン以降にリリースされたバージョンをご利用ください。

***
***


## ファームウェアの手動更新
ここではファームウェアを手動で更新する方法を説明します。
必要のない限りはこの方法を使わずにAPT をお使いください。

1. ファームウェアファイルをご用意ください。ZIA C3 では`BOOT.BIN` と`uboot.env`、ZIA C2 では`soc_system.rbf` です。

2. ファームウェアファイルが置かれる領域を`/media/card/` にマウントしてください。デフォルト設定ではブート時に自動的にマウントされるので、この操作は不要です。
    ```console
    $ sudo mount <partition> /media/card/
    ```

`<partition>` はブートの設定により以下より選択してください。
 - ZIA C3 eMMC ブート：`/dev/mmcblk0p1`
 - ZIA C3 SD ブート：`/dev/mmcblk1p1`
 - ZIA C2：`/dev/mmcblk0p1`

3. ファームウェアファイルを`/media/card/` にコピーしてください。念のため、元のファイルのバックアップを取ってください。

4. `sudo sync` を実行してください。