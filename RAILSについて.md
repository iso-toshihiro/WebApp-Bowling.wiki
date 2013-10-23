テスト環境のDBを作成する場合  
以下のコマンドを実行
```
RAILS_ENV=test bundle exec rake db:migrate:reset && bundle exec rake db:seed
```