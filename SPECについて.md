###rspecの実行の仕方  
bundle exec rspec ファイル名  
例えば、コントローラーのテストを流したい場合  
```
bundle exec rspec spec/controllers
```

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