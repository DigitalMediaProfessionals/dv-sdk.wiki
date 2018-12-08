## レジスタ

|オフセット|レジスタ|R/W|機能|備考|
|---:|:---|:---|:---|:---|
|0x0000|GPI_00|R|DIP_SW(S6) 状態リード||
|0x0010|GPI_P0|R|Push_SW(S2) 状態リード||
|0x0014|GPI_P1|R|Push_SW(S3) 状態リード||
|0x0018|GPI_P2|R|Push_SW(S4) 状態リード||
|0x001C|GPI_P3|R|Push_SW(S5) 状態リード||
|0x0020|GPO_0|RW|LED出力(LED1-4)|Read Modify Write 必要|
|0x0030|GPIO_00||PF_IO0(K12)用 GPIO制御||
|0x0034|GPIO_01||PF_IO0(K13)用 GPIO制御||
|0x0038|GPIO_02||PF_IO0(F13)用 GPIO制御||

### レジスタ詳細
#### GPI_00
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:4|-|Reserved||
|3|R|CB S6-4 の状態(0:ON, 1:OFF)||
|2|R|CB S6-3 の状態(0:ON, 1:OFF)||
|1|R|CB S6-2 の状態(0:ON, 1:OFF)||
|0|R|CB S6-1 の状態(0:ON, 1:OFF)||

#### GPI_P0
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:1|-|Reserved||
|0|R|CB S2 の状態(0:Pushなし, 1:Pushあり)||

#### GPI_P1
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:1|-|Reserved||
|0|R|CB S3 の状態(0:Pushなし, 1:Pushあり)||

#### GPI_P2
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:1|-|Reserved||
|0|R|CB S4 の状態(0:Pushなし, 1:Pushあり)||

#### GPI_P3
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:1|-|Reserved||
|0|R|CB S5 の状態(0:Pushなし, 1:Pushあり)||

#### GPO_00
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:2|-|Reserved||
|1|RW|RF_IO0 DIR(0:Input, 1:Output)|Hi-z出力はInputで対応|
|0|R|Input時 入力データ||
|0|RW|Output時 出力データ||


#### GPO_01
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:2|-|Reserved||
|1|RW|RF_IO1 DIR(0:Input, 1:Output)|Hi-z出力はInputで対応|
|0|R|Input時 入力データ||
|0|RW|Output時 出力データ||

#### GPO_02
|ビット|R/W|機能|備考|
|---:|:---|:---|:---|
|31:2|-|Reserved||
|1|RW|RF_IO2 DIR(0:Input, 1:Output)|Hi-z出力はInputで対応|
|0|R|Input時 入力データ||
|0|RW|Output時 出力データ||

