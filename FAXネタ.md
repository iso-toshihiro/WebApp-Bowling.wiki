## FAXのテスト送信の送達ステータスを確認する方法
FAX案件のid(トランザクションID)が`x`とすると、テスト送信の案件IDはだいたい`x+1`(違う場合もある)。   
テスト送信案件IDとステータス
```
Facsimile.find_by_parent_transaction_id(x)
Facsimile.find_by_parent_transaction_id(x).id
Facsimile.find_by_parent_transaction_id(x).status
```
テスト送信`Facsimile`の`parent_transaction_id`が本送信案件のIDである。

## FAXの再送信案件を作る方法
変更するカラムは  
Facsimileテーブル

|カラム名 | 値 |
|:--------:|:---:|  
|status | 50101 |  
|delivery_end_at | DateTimeで過去の時間に | 
  
FaxContactテーブル 

|カラム名 | 値 |
|:--------:|:---:|  
|status  | 101 |  
  
railsコンソール上で、まるまるコピー。もしくは、ファイルにして、`require file.rb`。←うまくいかない
```ruby
def make_retry(id)
  fax = Facsimile.find(id)

  fax.status = 50101
  fax.delivery_end_at = DateTime.now - 1
  fax.save

  contact = Facsimile.find(id).fax_contacts.last
  contact.status = 101
  contact.save
end
```
実行例
```ruby
make_retry 13
```

## PDFの処理（間違っているかも）
PDFにはメディアボックス(メディアサイズ)とクロップボックス(トリミングサイズ)が存在する。  
クロップボックスはAdobe Readerのプロパティで表示されるサイズ。  
ruby側（2-1の次へ）　mediabox  
W2P　cropbox  
ICA　cropbox  
で判定

## ローカルでFAX自由差込の編集ページを開く方法
nexlink2のwikiで  
「NEXLINK BASICの仕様について」 → 「自由差し込みについて」 → 「ここ にアクセスする」  
「ここ」をクリックして「このまま続ける」でコードを表示させる。  
一度表示させたら、そのページは閉じてもよい。  
application.ymlの設定が正しければ、自由差込の編集ページが開ける。  
「ここ」へのリンク  
https://lb-wpl-vpc-902131504.ap-northeast-1.elb.amazonaws.com/policyfile.xml