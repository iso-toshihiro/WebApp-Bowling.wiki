## FAXのテスト送信の送達ステータスを確認する方法
FAX案件のid(トランザクションID)が`x`とすると、テスト送信の案件IDはだいたい`x+1`(違う場合もある)。   
テスト送信案件IDとステータス
```
Facsimile.find_by_parent_transaction_id(x)
Facsimile.find_by_parent_transaction_id(x).id
Facsimile.find_by_parent_transaction_id(x).status
```
テスト送信`Facsimile`の`parent_transaction_id`が本送信案件のIDである。