[リファレンス](http://docs.ruby-lang.org/ja/2.0.0/doc/index.html)
[[Ruby class]]  
[[正規表現|regular expression]]  
Method-> try present? freeze
# クラスメソッドの定義
```rb
class ClassNmae
  class << self
    def method
    end
  end
end

class ClassNmae
  def self.method
  end
end
```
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
# メソッド
### Obj#try メソッド
例えば、`user.name`を`user.try(:name)`として使用。  
userがnilの場合、`user.name`はNoMethodErrorになるが、
`user.try(:name)`はnilを返してくれる。
```ruby
user = nil
user.name => NoMethodError
user.try(:name) => nil
```
### present?　メソッド
Railsで追加されたメソッド。!brank?を実行。  
unless hoge.blank? = if hoge.present?  
とできる。  
blamk?はnilか空のオブジェクトを判定する。
### Obj#freeze メソッド
オブジェクトを凍結、変更を不可能にする。  
凍結状態のオブジェクトを変更しようとすると、**Ruby1.8**では*TypeError*が、**Ruby1.9**では*RunTimeError*の例外が出る。

## extendとinclude
#### extend
extendは特異クラスとして取り込み、特異メソッド(クラスメソッド)として使えるようにする。
```ruby
module IncludedModule
  def class_method
    p 'class_method hello'
  end
end

class ExtendClass
  extend IncludedModule
end

ExtendClass.class_method
```
```
"class_method hello"
```
#### include
includeはクラスやモジュールに他のモジュールをインクルード（Mix-in）します。取り込んだメソッドはインスタンスメソッドとして使えるようになる。
```ruby
module IncludedModule
  def instance_method
    p 'instance_method hello'
  end
end

class IncludeClass
  include IncludedModule
end

IncludeClass.new.instance_method
```
```
"instance_method hello"
```

## Rubyで外部コマンド(shellコマンドとか)を実行する
### バッククォート
`` ` ``を使う。←ちなみにこれはバッククォート２つで囲んでいる。
```
`pwd`　=> "/User/name/ruby/¥n"
`hostname`
`date`
```
[こちらを参考](http://qiita.com/tyabe/items/56c9fa81ca89088c5627)

## Process
### Process#pid
カレントプロセスのプロセスIDを返す。変数`$$`も同じ。
```
Process.pid => 2094
$$ => 2094
```

