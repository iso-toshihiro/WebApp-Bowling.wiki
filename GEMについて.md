## Resque
http://satorumpen.blogspot.jp/2014/02/resque.html

## Spring
`rake`や`rspec`、`rails console`の実行時間を早くできる?
```
bundle exec spring rake routes
bundle exec spring rails cosole
bundle exec spring rspec spec/~
```

##ActiveRecord
destroy_all ←関連したモデルまで削除できる  
#### ActiveRecordでSQLを直に打ちたいとき
```rb
ActiveRecord::Base.connection.select('show index from emails')
```
あるいは、`find_by_sql`を使う。

## Fakerの拡張
`config/initialize/****.rb`としておき、以下のようにファイルを書くと拡張が可能。(モンキーパッチ)
Pathを指定する必要があるかも?
```rb
module Faker
  class PhoneNumber < Base
    class << self
      def phone_number
        numerify(fetch('aaa.bbb'))
      end
    end
  end
end
```