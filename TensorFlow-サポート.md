DMP はDV 700 をTensorFlow の一つのバックエンドとして登録して実装しました。既存のTensorFlow アプリケーションがもしPython で書いたならそのままAI FPGA モジュールで実行できます。C/C++ で書いたアプリケーションもビルドし直せば実行できます。

**注:** TensorFlowサポートベータリリースは1.14.0ベースです。TensorFlowのサポートはZIA C3モジュールのみになります。ZIA C2モジュールでTensorFlowをサポートする予定はありません。

# インストール
TensorFlowベータリリースパッケージはDMP APTリポジトリに置かれます。DMP APTリポジトリを設定する手順については、[このページ](SDKの更新とDMPの新パッケージのインストール)を参照してください。

以前にtensorflow ALPHAパッケージをインストールしたことがある場合は、まず次のコマンドを実行して、以前のインストールをアンインストールしてください。

```console
$ sudo python3 -m pip uninstall tensorflow
```

そして、次のコマンドを使ってDMP APTサーバーからベータ版をインストールしてください。

```console
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install zia-python3-tensorflow
```

これらのコマンドはファームウェアとドライバをバージョン7.21.20190729（以降）に更新してから、tensorflowパッケージをインストールします。

# 実行
TensorFlow のインストール後に、ネットワークの推論をお試しいただけます。

YOLOv3-tiny をすぐに試すには、DV SDK を[このページ](SDKの更新とDMPの新パッケージのインストール) を参考にして更新してください。
その後、下記のコマンドでアプリケーションを実行してください。

```console
$ cd dv-sdk/application/YOLOv3TF
$ ./YOLOv3TF.py --image-dir ../bin/images_yolo/XPT/
```

このコマンドにより、`bin/images_yolo/XPT` 以下にあるすべての画像が処理され、推論結果が`output` ディレクトリ内に作成されます。（すべての画像を処理するには時間がかかります。）

# **ベータリリースにおける制限**
* すべての層がAI プロセッサで処理されるわけではなく、CPU で処理される層もあります。そのため処理速度はまだ遅いです。