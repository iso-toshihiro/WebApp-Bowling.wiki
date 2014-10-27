# [Ajax入門](http://www.ajaxtower.jp/ini/)

Java ScriptとXMLを使って非同期にサーバとの間の通信を行う。  
Ajaxではサーバとの通信で随時サーバからデータを読み取ってホームページを書きかえられる。

### XMLHttpRequest


### レスポンス
レスポンスはjson形式で返すので、返し方をアクションで`respond_to`で指定する必要がある。  
`action.json.jbuilder`のファイルを用意してやる。(GEM jbuilderが必要。)  
[参考](http://railscasts.com/episodes/320-jbuilder?language=ja&view=asciicast)