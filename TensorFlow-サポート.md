**注:** TensorFlow サポートはまだ**アルファ** バージョンです。お試しいただくことはできますが、DMPはいかなるサポートや保証も提供いたしません。
TensorFlow サポートはZIA C3 モジュールでのみ有効です。
ZIA C2 モジュールでTensorFlow をサポートする予定はありません。

# インストール
TensorFlow サポートのアルファリリースはPython のpip パッケージとして提供されます。
下記のコマンドでパッケージをDMP サーバーからインストールしてください。

```console
$ sudo apt install python3-h5py
$ sudo python3 -m pip install https://zia-download.dmprof.com/tensorflow/alpha/tensorflow-1.13.1-cp36-cp36m-linux_aarch64.whl
```

上記のコマンドにおける認証のためには`zia-download@dmprof.com` のユーザーアカウントをご利用ください。
このアカウントはAPT サーバー向けのユーザーアカウントと同じです。

`pip` モジュールがインストールされてないというエラーが出た際には、まず下記のコマンドで`pip` をインストールしてください。

```console
$ sudo apt install python3-pip
```

# 実行
TensorFlow のインストール後に、ネットワークの推論をお試しいただけます。
アルファリリースでは、YOLOv3-tiny とResNet50 が動作することを確認済みです。

YOLOv3-tiny をすぐに試すには、DV SDK を[このページ](SDKの更新とDMPの新パッケージのインストール) を参考にして更新してください。
その後、下記のコマンドでアプリケーションを実行してください。

```console
$ cd dv-sdk/application
$ git checkout tf-alpha
$ cd YOLOv3TF
$ ./YOLOv3TF.py --image-dir ../bin/images_yolo/XPT/
```

このコマンドにより、`bin/images_yolo/XPT` 以下にあるすべての画像が処理され、推論結果が`output` ディレクトリ内に作成されます。（すべての画像を処理するには時間がかかります。）

# **アルファリリースにおける制限**
* 現在はYOLOv3-tiny とResNet50 のみ動作確認が済んでおります。ほかのネットワークは正常に動作しないことがあります。
* すべての層がAI プロセッサで処理されるわけではなく、CPU で処理される層もあります。そのため処理速度はまだ遅いです。