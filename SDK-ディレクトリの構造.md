### SDK パッケージの構造は以下の通りです
<pre>
SDK root
├─application            : サンプルアプリケーションのソースコード
│  ├─bin                 : ビルドされた実行ファイルの出力ディレクトリ
│  │  ├─images           : ImageNet タイプサンプルのテスト画像
│  │  └─images_yolo      : YOLOv3 サンプルのテスト画像
│  ├─common              : レンダリングユーティリティライブラリ
│  ├─model               : テストCNN モデルの定義と重み
│  ├─CaffeGoogLeNet      : Caffe GoogLeNet サンプルのソースコード
│  ├─CaffeGoogLeNetCam   : Caffe GoogLeNet のカメラバージョンサンプルのソースコード
│  ├─CaffeMobileNet      : Caffe MobileNet サンプルのソースコード
│  ├─CaffeSqueezeNet     : Caffe SqueezeNet サンプルのソースコード
│  ├─KerasGoogLeNet      : Keras GoogLeNet サンプルのソースコード
│  ├─KerasMobileNet      : Keras MobileNet サンプルのソースコード
│  ├─KerasSqueezeNet     : Keras SqueezeNet サンプルのソースコード
│  ├─SegNetBasic         : SegNetBasic サンプルのソースコード
│  ├─YOLOv3              : YOLOv3 サンプルのソースコード
│  └─YOLOv3Camera        : YOLOv3 のカメラバージョンサンプルのソースコード
├─dv-fb-driver           : DMP PDC fbdev カーネルドライバのソースコード
├─dv-kernel-driver       : DMP DV コアのカーネルドライバのソースコード
├─dv-user-driver         : DMP DV コアのユーザ空間ドライバのソースコード
└─tool                   : ネットワーク変換ツール
</pre>