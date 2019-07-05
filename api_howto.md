# API：共通仕様

## コール方法

### Method

下記のみ受け付ける

* GET：取得
* POST：追加
* PUT：更新
* DELETE：削除

### Url

パラメータなしの場合の例

`/api/v1/sampleapi/`

パラメータありの場合の例（Apiによる）

`/api/v1/sampleapi/999/`

### Header

以下は共通

* content-type: application/json
* api-key: アプリケーションごとに発行されたAPIキー

### Body

JSON形式（内容はAPIによる）