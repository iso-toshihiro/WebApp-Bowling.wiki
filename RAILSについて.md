テスト環境のDBを作成する場合  
以下のコマンドを実行
```
RAILS_ENV=test bundle exec rake db:migrate:reset && bundle exec rake db:seed
```
  
### DBの確認
ローカルではDBは見れないので、rails上のコンソールで確認  
```
bundle exec rails dbconsole
```
PWは  
```
show databases;
```
でDBが入っているか確認  

### ローカルで初ログイン
```
rake db:seed
```
seedを流して、カンパニーを作成
###railsサーバー起動
railsサーバを起動するときはPumaを入れる。
```
bundle exec rails server Puma
```
Pumaを入れないと、デフォルトでweblicが立ち上がり、アラートがばんばん出る。

###デザインが崩れたら、キャッシュクリアをしてみよ