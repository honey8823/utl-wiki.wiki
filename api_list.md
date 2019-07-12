# API一覧


* E ... トークン不要
* R ... トークン必要
* A ... 管理者アカウントのみ許可

|uri|GET|POST|PUT|DELETE|備考|
|:--|:-:|:--:|:-:|:----:|:---|
|/apikey/|○|○|-|-|管理者APIキーのみ許可 / GETはページャ非対応|
|/apikey/000/|-|-|○|○|-|
|/auth/|-|○|○|○|-|
|/help/|○|○|-|-|GETはページャ非対応|
|/help/000/|○|-|○|○|-|
|/information/|○|○|-|-|-|
|/information/000/|○|-|○|○|-|
|/notice/|○|○|-|-|GETはページャ非対応|



*1 ... ページャー非対応

* [[Apikey|api_apikey]]
* [[Auth|api_auth]]