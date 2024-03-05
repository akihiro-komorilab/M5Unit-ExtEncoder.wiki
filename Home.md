## 機材構成

|  名称 |  | URL |
| ---- | ---- | ---- |
| ロータリーエンコーダ | 1回転100パルス、アブソリュート型 | https://www.amazon.co.jp/dp/B08QW4CN5Z |
| インターフェースユニット | M5Stack用Ext エンコーダユニット | https://www.switch-science.com/products/9006 |
| M5Stack BasicやCore 2など|  | https://www.switch-science.com/products/9010 or https://www.switch-science.com/products/9349 |
| ホイール用輪ゴム | 和気産業 ゴムバンド #25 15X100mm | https://www.amazon.co.jp/dp/B012W1GIN2 |
| ホイールのCADデータ|  | https://drive.google.com/file/d/1rX5A7qw-p7Nhj5JTh_c_VBpbivn8YtGa/view?usp=drive_link |

## ビルドと書き込み
[PlatformIO](https://platformio.org/) を使用する。

## 利用方法
詳細は `src/main.cpp` を参照のこと。
### エンコーダの値を取得する
`encoder.getEncoderValue()```
### ホイールの周長[mm]を設定する 
`encoder.setPerimeter(uint32_t perimeter)`

この値は`getMeterValue()`の戻り値に影響する。

## 留意事項
* 画面描画は時間がかかるためパルスの検出精度に影響する。精度を高めたければ時間のかかる処理は最低限に抑えた方が良い。
* ホイールの周長が長くなればなるほど角度分解能は下がるが、同じ距離を走行した場合のパルスの数は減る。角速度が高くなりすぎて値が飛ぶ場合にはホイールを大径化すると効果的。

## デモ
[![](https://img.youtube.com/vi/Uv4n_Sw3WxQ/0.jpg)](https://www.youtube.com/watch?v=Uv4n_Sw3WxQ)