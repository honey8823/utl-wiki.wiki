# API:Auth

/auth/

認証管理用トークンの発行・リフレッシュ・無効化用のAPI<br>
※このAPIにおける引数のトークンはHeaderではなくBodyで扱う

使用方法

* ログイン時はPOSTでID/passによるトークン発行
* ログイン状態が必要なAPIのコール時は、そのトークンをヘッダに付加する
* トークンの有効期限が切れているときは、一定期間内（非公開）にPUTでリフレッシュすることでID/passの再入力を回避可能
    * リフレッシュの期限も超えている場合は再度POSTでのログインから
* ログアウト時など、リフレッシュもせず無効にしたいときはDELETE

## POST /auth/

トークンの発行を行う

* 管理者用APIキーのみで動作
* 管理者アカウントのトークンでのみ動作
* POSTパラメータ
    * login_id : ログインID
    * password : パスワード
* 戻り値
    * token : トークン（64字）
    * token_expire_date : トークンの有効期限（yyyy-mm-dd hh:mm:ss の形式の文字列）

## PUT /auth/

トークンのリフレッシュを行う

* POSTパラメータ
    * token : トークン（64字）
* 戻り値
    * token : 再発行されたトークン（64字）
    * token_expire_date : トークンの有効期限（yyyy-mm-dd hh:mm:ss の形式の文字列）

## DELETE /auth/

トークンの無効化を行う

* POSTパラメータ
    * token : トークン（64字）
* 戻り値
    * なし