* [[gitコマンド]]
* [スキーマファイル関連](https://github.com/iso-toshihiro/WebApp-Bowling/wiki/git%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%B9%E3%82%AD%E3%83%BC%E3%83%9E%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E9%96%A2%E9%80%A3)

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
### ローカルブランチにリモートのブランチをマージする
ローカルのブランチにリモートのdevelopブランチを取り込む場合
```
git merge <取り込みたいブランチ>
例
git merge origin/develop
```
さらに安全で丁寧にやるには、最新のdevelopをローカルのdevelopに取り込んで、ローカルのdevelopを取り込む。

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
###コミットコメントを変更する
```
git commit --amend
```
本来は前回のコミットに今回の変更も付け加えたい時に使用するコマンド。同時にコミットコメントも変更できる。

##スキーマファイル関連
###スキーマファイルの更新
スキーマファイル`schema.rb`を直接書き換えることはまず無い。  
`<大原則>`マイグレーションファイルを作り、マイグレート`be rake db:migrate`してスキーマファイルを更新する。 
マイグレーションファイルを追加しただけ(マイグレートしていない)のコミットのブランチを持ってきた場合、マイグレートするとスキーマファイルが更新されるという奇妙な現象が起こる。(このケースはよくある！)こうなると、スキーマファイルをpushするとかしないとブランチを移動することもできなくなる。  
スキーマファイルも当然、gitで管理されるファイル。

###DBが違う内容のブランチを移動する場合(スキーマファイルが更新された場合とか)
```
be rake db:migrate:reset
git checkout <ブランチ名>
be rake db:migrate:reset
be rake db:seed
be rake db:test:prepare
```
一回目の`be rake db:migrate:reset`でDBをすべて捨てる。  
二回目の`be rake db:migrate:reset`でDBを作り直す。  
カンパニーIDも消えているので、`be rake db:seed`で作り直す。  
テスト環境も再セット。
###migrateしたらスキーマファイルが更新された場合
migrateしたら、スキーマファイルの更新がcommitされていない場合がある
```
git reset --hard
```
これで、ワークツリー、インデックスをHEADに戻す。ワークツリー、インデックスの変更は消えるので注意する。
##stashについて
現在のブランチのワークツリーを一時的に保存するコマンド。  
※stash(v)こっそりしまう、隠す;蓄える
```
git stash (save)             ←現在のブランチのワークツリーを一時的に保存する。 
git stash save "message"     ←現在のブランチのワークツリーをメッセージ付きで一時的に保存する。
git stash list               ←現在保存されているstashを確認する。
git stash pop (stash@{1})    ←スタッシュの最新のもの(stash@{0})(指定すればstash@{1})をブランチに適用し、保存したものを削除する。
git stash apply (stash@{1})  ←スタッシュをブランチに適用し、保存したものは削除しない。
git stash drop (stash@{1})   ←スタッシュを削除する。
```