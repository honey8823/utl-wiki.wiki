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
* token: 認証用のアクセストークン（必要に応じて付加）

### Body

JSON形式（内容はAPIによる）

### 戻り値

JSON形式（内容はAPIによる）

エラー時は以下の形
* err：エラーコード、下記のいずれか
	* 1：ユーザー入力が不正
	* 2：システム不具合
	* 3：存在しないAPIなど
	* 4：認証失敗
* msg：エラーコードの補足メッセージ