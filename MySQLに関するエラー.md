生じたエラー  
gem install mysql2でエラー  
gem install mysql2 -- --with-mysql-dir=\"D:/Program Files/MySQL/MySQL Server 5.5\"  
を自分の環境に合わせて実行  
  
app実行時にmysql2.rbが無いとエラーが出た場合、Rubyのbin配下にlibmysql.dllを入れておく。  
  
rails server はデータベースを作成した後でないと、エラーが生じる。  
データベースの作成は　rake db:create  
DBができたか確かめるには、MySQLでmysql> show databases;  
  
MySQLのユーザーにアクセスできないエラーは  
ユーザーにグローバルレベルでALL権限を付与  
grant all on *.* to 'user'@'host';    

参考ページ  
http://www.rubylife.jp/rails/model/index2.html  
http://d.hatena.ne.jp/choripon/20110813/1313217565  
  
  