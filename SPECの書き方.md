## 外側のブロック describe
一番外側のブロックにテスト対象のクラスを宣言しておく。  
二番目のdescribeにコメントやメソッド名を入れる。（例えば、○○メソッドなど）ここでは、整理する目的。
```
describe <クラス名> do
  describe "コメント、メソッド名" do
  end
end
```

## テストの事前準備　before
テスト本文(it)の前にbeforeでテストの前処理を行う。
```ruby
before :each do
end
```
```ruby
before :all do
end
```
:eachは各itの前に毎回行う。  
:allはdescribeで一回だけ行う。


## テスト本文 it
itの基本的な構文
```ruby
it "テストの説明" do
  [テスト対象のオブジェクト].[テスト対象のメソッド].should == [結果]
end
```
### メソッド群
* shoud_not
* be_true

## 例外が発行されたかどうかのチェック
```ruby
proc{[ターゲットオブジェクト].[ターゲットメソッド]}.should raise_error
```

