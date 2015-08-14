* [[Turnipの書き方]]
* [スタブとモック](https://github.com/iso-toshihiro/WebApp-Bowling/wiki/SPEC%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9#%E3%82%B9%E3%82%BF%E3%83%96%E3%81%A8%E3%83%A2%E3%83%83%E3%82%AF)

## Rspecのテンプレート構造
```ruby
describe 'テスト対象' do
  context '状態' do
    describe 'テスト対象メソッド' do
      context '与える入力' do
        it '期待する出力'
      end
    end
  end
end
```
## 外側のブロック describe
一番外側のブロックにテスト対象のクラスを宣言しておく。  
二番目のdescribeにコメントやメソッド名を入れる。（例えば、○○メソッドなど）ここでは、整理する目的。
```
describe <クラス名> do
  describe "コメント、メソッド名" do
  end
end
```
もし、入力によって出力が変化する場合には、その入力ごとにコンテクストを分ける。コンテクストは、同値分割や境界値分析を意識するとよい。
コンテクストは「〜の場合」と記述する場合が多い。
contextは「～の場合」、it は「～であること」になるようにする。  
インスタンスメソッドの場合は下記のように "#～" で書きます。クラスメソッドの場合は".～"になるようにしてます。
### context
テストにはおおよそどうなっているという状態があり、その状態の時に何をするとどうなるか？の検証になる。  
その状態を作るのがbeforeであり、状態を説明するのがcontext。(by kusumoto)
```rb
context '通常案件とリストレンタルの案件が存在するとき' do 
  before do 
    # contextを満たすcreateを実行
  end
  
  specify do 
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
itの基本的な構文(昔は`specify`を使っていた)
```ruby
it "テストの説明" do
  [テスト対象のオブジェクト].[テスト対象のメソッド].should == [結果]
end
```
### メソッド群
* shoud_not
* be_true

### expect記法
should記法は古い。expectで書く。
```ruby
foo.should → expect(foo).to 
foo.should_not → expect(foo).not_to 

expect(foo).to eq bar
expect("a string").not_to match /a regex/
expect([1, 2, 3]).to match_array [2, 1, 3]

expect(foo).to be < bar  # <=, >, >= も同様
expect(find().text).to be_blank 
```


## 例外が発行されたかどうかのチェック
```ruby
proc{[ターゲットオブジェクト].[ターゲットメソッド]}.should raise_error
```

### `let`と`let!`
`let`はRspecのdescribeブロック内で「メモ化されたヘルパーメソッド（memorized helper method）」を定義するメソッド。  
`let` で定義されたメソッドは、初回呼び出しの際の戻り値を覚えておいて(メモ化しておいて)、毎回同一のオブジェクトを返す。  
`let` で定義されたメソッドは、各 specify ブロックで記述されたコード（example）の実行が終わると戻り値の記憶を失う。 
itはspecifyやexampleと置き換えができる。  
itはかつてspecifyだった。 
```ruby
let(:path) { '/api/videos.json' }
let(:user) { create() }
#userやpathが呼ばれた時にオブジェクトを作る。
```
`let`はオブジェクトが呼ばれた時に作成する。`let!`はその場でオブジェクトを作成する。  
N2プロジェクトでは、できるだけ`let`を使用する。
  
### subject
subject を使うと、 subject ブロックの評価結果が it 内の should のレシーバになる。
```ruby
subject{....}
it{ should ... }
例
subject{ @filter }
it{ should be_true }
# @filter.should be_true と同じ
```

###deviceのテストヘルパー sign_in, sign_outメソッド
  
ユーザー管理を行うために、ユーザー登録、認証・認可のRailsプラグイン Dvise 

##コントローラーのテスト
* ページにアクセスしてサクセスが返ることと、期待するテンプレートを表示することを確認する
 * 画面にアクセスするのは `get :アクション名, {引数: 値}`
 * 成功が返るのは `response.should be_success`
 * テンプレートの表示判定は `response.should render_template("XXXX")`
 * インスタンス変数(@user)のチェックは `expect(assigns[:user]).to include 'user'`  
     インスタンス変数がハッシュの場合 `expect(assigns[:user][key][sub_key]).to include 'user'`
```
get :index, { facsimile_id: fax.id }
```

参考：http://d.hatena.ne.jp/koda_hd28v/20110223/1298476724

## スタブとモック
### Method Stubs
method stubsの書き方は３種類。  
`book`オブジェクトの`title`メソッドを呼び出すと、`'The RSpec Book'`が返ってくる。
```ruby
allow(book).to receive(:title) { "The RSpec Book" }
allow(book).to receive(:title).and_return("The RSpec Book")
book = double("book", :title => "The RSpec Book") #ショートカット記法。第一引数は名前で、failuerの時に表示される。
```
### スタブの書き方
##### `Obj#method`の場合
```rb
Obj.stub(:method).and_return(戻り値)
```
##### `Obj.method(param).method_2(hash).method_3`のスタブの書き方
```rb
Obj.stub_chain(:method, :method_2, :method_3).with(param).with(aaa: 'hash').with().and_return(戻り値)
```