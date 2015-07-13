### helper
### 
Railsにはviewを助けるヘルパーメソッドが用意されている。  
例えば、`link_to`とか。  
`app/helper`配下にファイルを置く。  
名前は`×××_helper.rb`など、`×××.html`で使用するヘルパーだと、限定することができる。
(`xxxxx_helper.rb`は、その`xxxxx`だけで使うヘルパーメソッドを定義)    
どうこでも使うヘルパーメソッドは`application_helper.rb`に書くと良い。  
railsで自動で読み込んでくれるので、require include などは必要ない。  
helperはどこからでも呼べてしまうので注意。同名のメソッドを作ってはいけない。


### decoratorとhelperとmodel
参考:http://shgam.hatenadiary.jp/entry/2014/09/17/194633  
http://ruby-rails.hatenadiary.com/entry/20140803/1407049200

