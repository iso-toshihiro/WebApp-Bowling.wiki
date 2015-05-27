* [[SPECの書き方]] 
* [[Turnipの書き方]] 
* [[Matcherリスト]] 

###rspecの実行の仕方   
bundle exec rspec ファイル名  
例えば、コントローラーのテストを流したい場合  
```
bundle exec rspec spec/controllers
```
行を指定して実行したい場合  
bundle exec rspec ファイル名のパス:行番号
```
bundle exec rspec spec/controllers/test_spec.rb:192
```
ただし、itsだけの項は指定できないので、以下のようにする。
```rb
context "×××の場合", :focus => true do
```
パラレルでturnipテストを流す場合(基本的なことはnexlink2のREADMEに書いてある)
```
bundle exec parallel_test --type turnip -n 3 spec/......
```
### rspecがすべて落ちる場合
1. MySQLエラーの場合、テスト環境のテーブルが準備されているかチェック  
`be rake db:test:prepare`

###リクエストスペックの実行の仕方
まず、`public/assets`を消去する。 次のステップで更新されるので、古いファイルを削除。 
次に、以下を実行。
```
bundle exec rake assets:precompile
```
`public/assets`が作成される。

そして、
```
bundle exec rspec spec/requests/
```

### fixturesの読み込み方
```rb
require 'active_record/fixtures' #必要ないかも
ActiveRecord::FixtureSet.create_fixtures(Rails.root.join('spec', 'fixtures'), 'corporations')
```

### assetsについて
Public配下にassetsがあると、サーバーは優先して、このファイルを見に行く。  
よって、更新したり、削除したりしても、残ったままになるので、  
assetsを作ったり、消したりしたら、サーバーを再起動。  
基本的に`public/assets`は存在しなくてよい。

## Jenkinsでのテスト実行
Jenkinsでのテスト実行はマージ先のブランチで、作業ブランチ（現在のブランチ）を取り込んでから実行する。  
よって、マージ先のブランチを取り込んでテストしないと、ローカルでのテストとJenkinsでのテストに差異が生じることがある。