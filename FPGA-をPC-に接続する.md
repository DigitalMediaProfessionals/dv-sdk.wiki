## FPGA をWindows PC に接続する
ここではFPGA をWindows PC に接続する方法を述べます。FPGA をほかのプラットフォームへ接続することも可能です。

1. [Tera Term](https://ttssh2.osdn.jp/) をインストールしてください。
2. USB ケーブルでFBGA ボードとPC をつなげてください。（USB to UART ブリッジドライバが必要になることがあります。[こちら](https://www.ftdichip.com/Drivers/VCP.htm) などをご利用ください。）
3. FPGA ボードの電源を入れ、Tera Term を開き、以下の設定で**新しい接続**（`ファイル -> 新しい接続...`）を開いてください。![Opening new connection with Tera Term](img/tera1.png)
4. シリアルポート（`設定 -> シリアルポート...`）を次のように設定してください。![Serial port setting](img/tera2.png)