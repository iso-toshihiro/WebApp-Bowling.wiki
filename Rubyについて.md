## ヒアドキュメント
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