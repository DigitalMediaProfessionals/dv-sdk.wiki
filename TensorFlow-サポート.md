DMP はDV 700 をTensorFlow の一つのバックエンドとして登録して実装しました。既存のTensorFlow アプリケーションがもしPython で書いたならば、そのままZIA C3 モジュールで実行できます。C/C++ アプリケーションもリビルド後に実行できます。

**注:** 最新のTensorFlow リリースは1.15.0ベースです。TensorFlow のサポートはZIA C3 モジュールでのみになります。ZIA C2モジュールでTensorFlow をサポートする予定はありません。

# インストール
TensorFlow リリースパッケージ (C ライブラリとPython パッケージの両方があります) はDMP APTリポジトリに置かれます。DMP APT リポジトリを設定する手順については、[このページ](SDKの更新とDMPの新パッケージのインストール)を参照してください。

以前にtensorflow ALPHAパッケージをインストールした場合は、まず次のコマンドを実行して以前のパッケージをアンインストールしてください。

```console
$ sudo python3 -m pip uninstall tensorflow
```

次に、以下のコマンドを使ってDMP APT サーバーから最新のリリースをインストールしてください。

```console
$ sudo apt update
$ sudo apt upgrade
$ sudo apt install zia-libtensorflow zia-python3-tensorflow
```

これらのコマンドはファームウェアとドライバをバージョン7.21.20191223（以降）に更新してから、tensorflow パッケージをインストールします。

# 実行
TensorFlow のインストール後に、ネットワークの推論をお試しいただけます。

YOLOv3-tiny をすぐに試すには、DV SDK を[このページ](SDKの更新とDMPの新パッケージのインストール) を参考にして更新してください。
その後、下記のコマンドでアプリケーションを実行してください。

```console
$ cd dv-sdk/application/YOLOv3TF
$ ./YOLOv3TF.py --image-dir ../bin/images_yolo/XPT/
```

このコマンドにより、`bin/images_yolo/XPT` 以下にあるすべての画像が処理され、推論結果が`output` ディレクトリ内に作成されます。（すべての画像を処理するには時間がかかります。）

# **最新リリースにおける制限**
* 学習はサポートされていません
* 次元数が4 までのテンソルがサポートされています。それ以上の次元のテンソルは動作しないことがあります
* 深層学習にて一般的に使われている層のみがテスト済みです。線形代数などの数学に関する関数は動作しないことがあります。その際には`with tf.device("/device:CPU:0")` ブロック内で非サポートの層を定義することで、AI プロセッサの代わりにCPU でそれらの層を処理できます。