## Herokuのweb上でDBを作成
* Overviewから`Installed add-ons`>`Configure Add-ons`
* `Add-ons`から`Heroku Postgres`を選択する
* プランを選んでDBを作成
* DBの`Settings`>`Database Credentials`から接続情報が確認できる

```
heroku run rails db:migrate RAILS_ENV=production --app [アプリ名]
```