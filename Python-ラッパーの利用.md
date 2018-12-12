この節ではDV ネットワークのPython ラッパの使い方を、GoogLeNet を例にして説明します。

この例では、DMP ツールに与えられた.ini ファイルで **python_module == gnet_wrap** と指定されているとします。

# 必要なもの
- Boost.Python(libboost-python-dev), Boost.Numpy(libboost-numpy-dev)
- libpython3.6-dev (お使いのPython のバージョンに合わせてご変更ください)
- jinja2

# ビルド方法
DV ネットワークのPython ラッパーモジュールを作成するには次のステップに従ってください。
（なお、サンプルコードはAI FPGA モジュール上で実行されるものとします。）

1. **python_module** オプションを指定して、DMP ツールからPython ラッパーのC++ ソースコードを生成してください。
2. 位置独立コード(PIC)のオプション（gcc であれば `-fPIC`）とともに、DV ネットワークのソースコードをコンパイルしてください。コンパイル方法については[アプリケーションのビルド](変換されたネットワークの利用方法#アプリケーションのビルド)をご覧ください。
3. Python ラッパーのソースコードをPIC オプションとともにコンパイルしてください。そのソースコードではPython ライブラリを用いているので、Python のインクルードディレクトリを適切にコンパイラに渡してください。
```console
# AI FPGA モジュール上にて
$ g++ -std=c++11 -O3 -fPIC -c -I/usr/include/python3.6 -o gnet_wrap.o gnet_wrap.cpp
```

4. コンパイルしてできたオブジェクトファイルを`-ldmpdv -lboost_python3 -lboost_numpy3` オプションとともにリンクして、Python ラッパーとなる動的共有ライブラリを作成してください。
そのファイル名は**gnet_wrap.so** でなくてはなりません。
ほかのDV ネットワークについては、gnet_wrap の部分をDMP ツール使用時に **python_module** で指定した名前に置き換えてください。
```console
# AI FPGA モジュール上にて
$ g++ -std=c++11 -shared -fPIC gnet_wrap.o CaffeGoogLeNet_gen.o dmp_network.o -o gnet_wrap.so -L/path/to/dv-user-driver -ldmpdv -lboost_python3 -lboost_numpy3
```
この共有ライブラリがPython モジュールとして扱われます。

# シンプルサンプル
ここでは作成したPython モジュールを用いてDV ネットワークの利用方法を、サンプルコードを用いて紹介します。
なお簡便のためエラーチェックはしません。

注： Python は作成した共有ライブラリを、通常のPython モジュールのように名前を指定して*import* できます。
```Python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import cv2
import numpy as np

import gnet_wrap as gnw


net = gnw.create()
try:
	# initialize
	gnw.initialize(net)
	gnw.load_weights(net, "path/to/DV_weight.bin/")
	gnw.commit(net)

	# get image
	img = cv2.imread("path/to/image_file")
	## Manipulate image according to DV network rule
	...
	## Be sure to call np.ascontiguousarray() before put_input()
	img = np.ascontiguousarray(img)

	# run network
	gnw.put_input(net, img)
	gnw.run_network(net)
	output = gnw.get_final_output(net)

	# after processing	
	...

finally:
	gnw.destroy(net)
```

# API リファレンス
ここでは`gnet_wrap` Python モジュールのAPI を紹介します。
これらのAPI はDV ネットワークにおいても同様です。

### create()
```Python
def create() -> int:
```
対象のDV ネットワークのオブジェクトを作成します。

返値はそのオブジェクトのID 番号です。

### destroy()
```Python
def destroy(id: int) -> None:
```
ネットワークオブジェクトを破棄します。

* `id` ネットワークオブジェクトのID 番号です。

### initialize()
```Python
def initialize(id: int) -> bool:
```
ネットワークオブジェクトを初期化します。

* `id` ネットワークオブジェクトのID 番号です。

関数の成功時には`True` が、そうでなければ`False` が返されます。

### load_weights()
```Python
def load_weights(id: int, weight_file: str) -> bool:
```
ネットワークの重みを読み込みます。

* `id` ネットワークオブジェクトのID 番号です。
* `weight_file` 重みファイルへのパスです。

関数の成功時には`True` が、そうでなければ`False` が返されます。


### commit()
```Python
def commit(id: int) -> bool:
```
ネットワークオブジェクトをコミットします。

* `id` ネットワークオブジェクトのID 番号です。

関数の成功時には`True` が、そうでなければ`False` が返されます。

### run_network()
```Python
def run_network(id: int) -> bool:
```
ネットワークを実行します。

* `id` ネットワークオブジェクトのID 番号です。

関数の成功時には`True` が、そうでなければ`False` が返されます。


### put_input()
```Python
def put_input(id: int, input: numpy.ndarray) -> None:
```
ネットワークに入力を与えます。

* `id` ID number of a network object
* `input` Input to the network. `input.dtype` must be `numpy.float16`.
Please be sure to call `np.ascontiguousarray(input)` just before calling this function.

* `id` ネットワークオブジェクトのID 番号です。
* `input` ネットワークへの入力です。`input.dtype` は`numpy.float16` でなくてはなりません。
またこの関数の前に`np.ascontiguousarray(input)` を必ず呼び出してください。

### get_final_output()
```Python
def put_input(id: int, index: int) -> numpy.ndarray:
```
* `id` ネットワークオブジェクトのID 番号です。
* `index` ネットワークのオブジェクトのインデックスです。

ネットワークの出力を返します。

### get_conv_usec()
```Python
def get_conv_usec(id: int) -> int:
```
* `id` ネットワークオブジェクトのID 番号です。

最後に畳み込み層の実行にかけた時間をミリ秒単位で返します。

### get_fc_usec()
```Python
def get_fc_usec(id: int) -> int:
```
* `id` ネットワークオブジェクトのID 番号です。

最後に全結合層の実行にかけた時間をミリ秒単位で返します。

### get_cpu_usec()
```Python
def get_cpu_usec(id: int) -> int:
```
* `id` ネットワークオブジェクトのID 番号です。

最後にCPU 層の実行にかけた時間をミリ秒単位で返します。


