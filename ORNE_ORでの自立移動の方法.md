ロボットに自律走行をさせる一連の流れをまとめる。
## ハードウェア
ORNE_ORのロボットフレームとモータドライバは以下のものを使用している
- [i-Cart mini](https://t-frog.com/products/icart_mini/)<br>
- [二軸モータドライバ TF-2MD3-R6](https://t-frog.com/products/motor_driver/)

## 環境構築
ROS noetic(Ubuntu20.04)をインストール後、[README](https://github.com/open-rdc/orne_or)に従い環境構築をする。

## モータドライバとの接続確認
- orne_or_setup/scripts内の、create_udev_rulesを実行
- モータドライバと接続し、/dev/sensorsにicart_miniがあることを確認する
 ```
$ ls /dev/sensors
icart_mini
```

## 2D LiDARとの接続確認

## i-Cart miniの走行パラメータ設定
以下のパラメータを調整する<br>
https://github.com/open-rdc/orne_or/blob/noetic-devel/orne_or_setup/config/orne_or.param<br>
パラメータ調整の方法<br>
https://www.roboken.iit.tsukuba.ac.jp/platform/wiki/yp-spur/parameter-file

## 地図の作成
## コストマップの作成
## waypoint manager





