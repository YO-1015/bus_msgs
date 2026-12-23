# bus_msgs

#![test](https://github.com/YO-1015/bus_msgs/actions/workflows/test.yml/badge.svg)

千葉工業大学の2026年度冬季シャトルバスダイヤ検索パッケージ（`mypkg`）で使用する、カスタムサービス型を定義した ROS 2 パッケージです。

## サービス定義

### `NextBus.srv`
出発キャンパスから次の発車時刻とダイヤ種別を問い合わせるサービスです。

* リクエスト
  * `string campus`: 出発キャンパス（`津田沼` または `新習志野`）
* レスポンス
  * `string departure_time`: 次の発車時刻（例: `09:35`、`運休` など）
  * `string schedule_type`: ダイヤ種別（`平日ダイヤ`、`土日祝ダイヤ`、`期間外`、`不明`）

## ライセンス

* このソフトウェアパッケージは、3条項BSDライセンスの下、再頒布および使用が許可されます。
* © 2026 Yuya Okino
