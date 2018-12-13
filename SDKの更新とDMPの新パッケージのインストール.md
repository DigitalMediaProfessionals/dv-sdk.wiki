AI FPGAモジュールがインターネットに接続している場合はSDKの更新とDMPの新パッケージのインストールは簡単にできます。

## SDKの更新

SDKはGitHub上で全部オープンソースで公開しています。SDKのソースを更新したい場合は以下のコマンドを実行してください。
```console
$ cd dv-sdk
$ git pull
$ git submodule foreach git checkout master
$ git submodule foreach git pull
```

## DMPパッケージの更新と新DMPパッケージのインストール

DMPが提供するパッケージはaptリポジトリを設置しています。ドライバ、ファームウェア、あるいは他のカーネルソースとかの新パッケージはUbuntuのaptコマンドからインストールできます。ただしまずはaptをDMP側のリポジトリを使うように設定する必要があります。

下記の手順でaptをDMP側のリポジトリを使うように設定します。

1. ログイン情報のaptコンフィグファイルを作ります。
    ```console
    $ sudo touch /etc/apt/auth.conf
    $ sudo chmod 0600 /etc/apt/auth.conf
    $ echo "machine zia-download.dmprof.com login <user> password <password>" | sudo tee -a /etc/apt/auth.conf
    ```
    上記のコマンドにはDMPから取得したユーザー名とパスワードの認証情報をいれてください。
 
2. DMPのリポジトリをソースリストに追加。
    ```console
    $ echo "deb https://zia-download.dmprof.com/apt/ubu1804/ /" | sudo tee -a /etc/apt/sources.list.d/dmp.list
    ```
3. aptパッケージリストを更新。
    ```console
    $ sudo apt update
    ```

DMPリポジトリを設定完了後、DMPが提供するパッケージは他のUbuntuパッケージと同じように更新やインストールできます。  
例えば、`sudo apt upgrade`はDMPパッケージを含めて全部のインストールされているパッケージを最新バージョンに更新します。`sudo apt install <package name>`は新しいDMPパッケージをインストールできます。

## DMPが提供するパッケージ

| Package | Description |
|:------- |:----------- |
| zia-driver-c3 | ZIA C3 AI FPGAモジュールのドライバパッケージ |
| zia-firmware-c3-emmc-100mhz | eMMCから起動時のファームウェア |
| zia-firmware-c3-sd-100mhz | SDカードから起動時のファームウェア |
| zia-kernel-source-c3 | カーネルソースのパッケージ |

例：`sudo apt install zia-kernel-source-c3`はカーネルソースを`/home/ubuntu/kernel/`にインストールします。カーネルソースはカーネルドライバーをビルドするとき必要になります。