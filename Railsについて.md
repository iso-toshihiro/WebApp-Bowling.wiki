[スキーマファイル関連](https://github.com/iso-toshihiro/WebApp-Bowling/wiki/Rails%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E9%96%A2%E9%80%A3)  
[DB関連]
(https://github.com/iso-toshihiro/WebApp-Bowling/wiki/Rails%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#db%E9%96%A2%E9%80%A3)  
[コーディング]
(https://github.com/iso-toshihiro/WebApp-Bowling/wiki/Rails%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0)  
[ログについて]
(https://github.com/iso-toshihiro/WebApp-Bowling/wiki/Rails%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%83%AD%E3%82%B0%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)  
[[ヘルパーについて|about helper]]

## 基本事項
### modeについて
Railsではmodeが3つある。develop, test, production。  
productionは本番、デモ環境で使用。  
`RAILS_ENV`でmodeを変える。
```
RAILS_ENV=test
RAILS_ENV=production
```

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

### デザインが崩れたら、キャッシュクリアをしてみよ
### 動作中に止めたいとき
`binding.pry`をコードの中に差し込む

#スキーマファイル関連
###スキーマファイルの更新
スキーマファイル`schema.rb`を直接書き換えることはまず無い。  
`<大原則>`マイグレーションファイルを作り、マイグレート`be rake db:migrate`してスキーマファイルを更新する。 
マイグレーションファイルを追加しただけ(マイグレートしていない)のコミットのブランチを持ってきた場合、マイグレートするとスキーマファイルが更新されるという奇妙な現象が起こる。(このケースはよくある！)こうなると、スキーマファイルをpushするとかしないとブランチを移動することもできなくなる。  
スキーマファイルも当然、gitで管理されるファイル。

###DBが違う内容のブランチを移動する場合(スキーマファイルが更新された場合とか)
```
be rake db:migrate:reset
git checkout <ブランチ名>
be rake db:migrate:reset
be rake db:seed
be rake db:test:prepare
```
一回目の`be rake db:migrate:reset`でDBをすべて捨てる。  
二回目の`be rake db:migrate:reset`でDBを作り直す。  
カンパニーIDも消えているので、`be rake db:seed`で作り直す。  
テスト環境も再セット。
###migrateしたらスキーマファイルが更新された場合
migrateしたら、スキーマファイルの更新がcommitされていない場合がある
```
git reset --hard
```
これで、ワークツリー、インデックスをHEADに戻す。ワークツリー、インデックスの変更は消えるので注意する。

# DB関連
### DBのテーブルにカラムを追加する、削除する
```
rails generate migration クラス名(ex:AddColumnToTable) カラム名:データ型 カラム名:データ型
rails generate migration クラス名(ex:RemoveColumnFromTable) カラム名:データ型 カラム名:データ型
```
クラス名には「Addカラム名Toテーブル名」という名前をつける。  
削除する場合は「Removeカラム名Fromテーブル名」となる。  
カラム名に関しては複数カラムを追加する場合は一つに指定できないので、別の文字でも良い。  
実行すると、マイグレーションファイルスクリプトが作成される。  
BASICの例
```
rails generate migration AddUseReservationNoticeToPostOnDemands use_reservation:boolean
rails generate migration AddUseReservationNoticeToEmails use_reservation_notice:boolean
```
### マイグレーションをロールバックする
```
rake db:rollback         #１つ戻る
rake db:rollback STEP=2  #２つ戻る
```
STEPで戻る数を指定できる。
#コーディング
### `redirect_to`の`*_url` と`*_path`について
`*_url`は絶対パス(http://.../...)で、`redirect_to`で用いる。HTTPの302リダイレクトの仕様上、絶対パスを使うのが妥当。  
`*_path`はルート相対パス(/.../...)で、`redirect_to`以外で使用する場合はこれで問題ない。特に`link_to`なんかでは、無駄な出力が省けるので便利。  
ちなみに、これらの自動的に宣言される特殊なパスは`$ rake routes`で確認できる。一番左のカラムに、`_url`及び`_path`を加えればOK。また、この命名はconfig/routes.rbで決定される。

### `save`と`save!`の違い
保存できなかった場合の振る舞いが違う。
* `save`は保存に失敗すると、falseを返す。
* `save!`は保存に失敗すると、例外ActiveRecord::RecordInvalidが発生する。  
  
ちなみにどちらもバリデーションは実行する。  
利用シーンの例  
* DBに保存できたかどうかによって、処理を分岐したいとき  
`save`を用いる。  
* トランザクション中にデータを保存したいとき  
`save!`を用いる。  
transactionメソッドは例外が発生した場合にロールバックするので、保存に失敗したら例外を発生させなくてはいけない。
```ruby
@city = City.new(:name => "tokyo")
begin
  City.transaction do
    @city.save!
  end
  p "成功"
rescue
  p "失敗！ロールバック"
end
```
### transaction
複数のレコードをまとめて更新したい時に使う。  
一つのレコードの更新には意味が無い。  
`update_arttributes!`で`!`がないと、例外が発生せず、ロールバックは発火しないので注意。

* コンソールでDBデータを操作、更新したいとき
`save`でも`save!`でもOK!!

### render(レンダリング)
viewのテンプレート(HTML)を呼び出す。  
renderにオプションをつけることができる。
```ruby
render オプション
```

|option|説明|
|--------|------|
|partial:| 部分テンプレートを表示する|
|action:|他のアクションのテンプレートを表示する|

BASICの例
```ruby
render partial: 'multisheet_excel_files/select_sheet'
```
`partial:`で `views/multisheet_exel_files/_select_sheet.html.haml` を呼び出している。   
部分テンプレートにローカル変数を渡す場合 `:locals` を使用
```ruby
render partial: 'user', locals: { val1: xxx, val2: yyy }
```
### provideヘルパー
layoutに動的にパラメータを引き渡したい時に使う。  
viewで  
パラメータをセットする
```haml
- provide(:key, value)
- provide(key: value)
```
パラメータを呼び出して使う
```haml
- yield(:key)
```
### current_page?
指定したURLが現在表示されていれば、trueを返す。
```ruby
current_page?(:controller 'home', :action 'index')  #トップページ
current_page?('/')  #トップページ
current_page?(:controller 'content/emails', :action 'index')  #メールの一覧ページ
current_page?('/content/emails')  #メールの一覧ページ
```
## referer
リファラ  
ページAから、リンクで別のページに遷移したとき、遷移元の情報(ページAの情報)のこと。URLとか。
アクセスログに記録されている。
### request
`request`でリクエストを送ってきたユーザのヘッダー情報や環境変数を取得できる。  
`request.referer`で参照元のURLを取得できる。  

# ログについて
railsではproductionモードとdevelopmentモード、testモードがある。  
productionモードで出力されたログはproduction.logに  
developmentモードで出力されたログはdevelopment.logに
それぞれ出力される。

production.logは運用チームが見やすいように整形して出力している。  
development.logはRailsの出力をそのまま出力している。

```rb
Rails.logger
```
これでログを書くと、自動的にpuroduction.logとdevelopment.logを切り分けてくれる。
cntroller内では
```rb
logger
```
でOK。

# Unicorn
Railsのようなもの  
アプリケーションサーバを立ち上げているアプリケーションサーバ