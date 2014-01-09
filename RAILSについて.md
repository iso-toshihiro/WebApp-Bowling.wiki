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

### `redirect_to`の*_url と*_pathについて
*_urlは絶対パス(http://.../...)で、redirect_toで用いる。HTTPの302リダイレクトの仕様上、絶対パスを使うのが妥当。  
*_pathはルート相対パス(/.../...)で、redirect_to以外で使用する場合はこれで問題ない。特にlink_toなんかでは、無駄な出力が省けるので推奨される。  
ちなみに、これらの自動的に宣言される特殊なパスは$ rake routesで確認できます。一番左のカラムに、_url及び_pathを加えればOKです。また、この命名はconfig/routes.rbで決定される。