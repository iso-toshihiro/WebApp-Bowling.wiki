### リモートのブランチA(branch_A)をローカルに持ってきたい
現在　ローカルのdevelopブランチ  
リポジトリの全ブランチの全部の情報をローカルに持ってくる。  
```
git pull
```
リモートのブランチA(branch_A)に移動する。リモートに移動するにはoriginで指定する。  
```
git checkout -t origin/branch_A
```

### 過去の状態に戻したい
3つの方法（reset、revert、checkout）  
１、checkout
checkoutでHEADを好きなcommitまで移動させ、commit時のソースを見ることができる。
```
git checkout <commitのハッシュ>
```
ここで、新しいブランチを作る。
```
git checkout -b <ブランチ名>
```

### ローカルでバッチを動かしたい
```
bundle exec foreman start
```
送信停止リストは登録作業をしただけでは、実際のメール、FAX作成画面で選べない。  
バッチが動いて、実際の送信停止リストを作成しないといけない。

###リモートで削除したブランチをローカルに反映させる
`git pull`では削除ブランチは反映されない
```
git fetch -p
```
