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

### `redirect_to`の`*_url` と`*_path`について
`*_url`は絶対パス(http://.../...)で、`redirect_to`で用いる。HTTPの302リダイレクトの仕様上、絶対パスを使うのが妥当。  
`*_path`はルート相対パス(/.../...)で、`redirect_to`以外で使用する場合はこれで問題ない。特に`link_to`なんかでは、無駄な出力が省けるので推奨される。  
ちなみに、これらの自動的に宣言される特殊なパスは`$ rake routes`で確認できます。一番左のカラムに、`_url`及び`_path`を加えればOK。また、この命名はconfig/routes.rbで決定される。