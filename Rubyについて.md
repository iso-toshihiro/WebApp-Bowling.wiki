[リファレンス](http://docs.ruby-lang.org/ja/2.0.0/doc/index.html)
[[Ruby class]]
# ヒアドキュメント
```ruby
string = <<EOS
  abcd
  efg
EOS

string1 = <<EOS.strip_heredoc
  abcd
  efg
EOS

string2 = <<-EOS.strip_heredoc
  abcd
  efg
 EOS

<実行結果>
string
  abcd
  efg

string1
abcd
efg
```
`.strip_heredoc`は行頭のインデントを消せる。  
`-EOS`は最終行のEOSの前にタブや空白を書ける。

# Object#try メソッド
例えば、`user.name`を`user.try(:name)`として使用。  
userがnilの場合、`user.name`はNoMethodErrorになるが、
`user.try(:name)`はnilを返してくれる。
```ruby
user = nil
user.name => NoMethodError
user.try(:name) => nil
```

### present?　メソッド
!brank?を実行。  
unless hoge.blank? = if hoge.present?  
とできる。  
blamk?はnilか空のオブジェクトを判定する。

