* route53でドメインを取る
* ルードドメインのホストゾーンに、CNAMEレコードを追加する
* herokuにドメインを登録する
```
$ heroku domains:add shiori.amanoiwato.link
```
## AWSのCertificateManagerでSSL化する。
* バージニア北部リージョンにする(ここにないとCloudFrontが認識できない)
* 証明書のリクエストを行う。
* ドメイン名を入力する。
* DNSの検証を選択する。
* CNAMEレコードの追加をして、しばらくすると検証に成功する。

## CroudFront
### オリジン
* オリジナルドメインにherokuのドメインを入れる
* プロトコルはHTTPSのみ
* デフォルトのキャッシュビヘイビア
* ビューワープロトコルポリシーをRedirect HTTP to HTTPSに
* 許可されたHTTPメソッドをGET, HEAD, OPTIONS, PUT, POST, PATCH, DELETEに
* キャッシュキーとオリジンリクエスト  
  Legacy cache settingsを選んで、ヘッダー、クエリ文字列、cookieを`すべて`にする

## Route53
* Aレコードを追加(shiori.amanoiwato.link → CloudFrontのドメイン)
