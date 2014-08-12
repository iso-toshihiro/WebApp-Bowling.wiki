### git pull --rebase
rebaseオプションをつけた場合は、fetch後の挙動がmergeではなく、rebaseとなる。  
参考：http://git-scm.com/book/ja/Git-%E3%81%AE%E3%83%96%E3%83%A9%E3%83%B3%E3%83%81%E6%A9%9F%E8%83%BD-%E3%83%AA%E3%83%99%E3%83%BC%E3%82%B9

### bundle list
インストールされているgemの一覧を見る
```
bundle list | grep nokogiri
```
gemのバージョンを確認できる。