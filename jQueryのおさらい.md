指定した要素(セレクタ)に何らかの操作が発生したタイミングで  
指定した要素(セレクタ)のHTMLやCSSを変更する。  

## jQueryの基本構造
```js
$(CSSセレクタ).イベント(function(){
  $(CSSセレクタ).メソッド;
});
```
つまり...
```
○○を.○○したとき(function(){
  ○○を.○○する;
});
```

## セレクタの基本
「操作が発生した要素」や「変更したい要素」を指定するのがセレクタ。  
セレクタの分類は以下の４つ。CSSと同じ書き方。
```js
$('#id')              /* id属性は文章内で一意。使いやすい */
$('.class')
$('Element')          /* 要素セレクタ。特定のHTML要素 */
$('Element element')  /* 特定の要素の内側にある要素 */
$(this)               /* 現在のHTML要素 */
```
例えば
```js
$('#main img')
```
id属性が「main」の要素内に存在するimg要素を指定できる。



## イベントのいろいろ
```js
$('セレクタ').hover(over, out)
$('セレクタ').toggle(fn1, fn2~)
$('セレクタ').click()
$('セレクタ').change()
$('セレクタ').focus()
```

## メソッドは
**Attributes** ..... 属性に関するメソッド  
**Manipulation** ... 要素に関するメソッド  
**CSS** ............ CSSに関するメソッド  
**Effects** ........ エフェクト効果に関するメソッド  

### uploadメソッド
type属性にfileを指定した`<input>`タグのidをjQueryで呼び出す。
```html
<input id="id_upload" type="file"/>
```
```js
$('#id_upload').upload(url, data, callback, type) 
``` 
url........送信先のurl。このurlにデータをpostする。(postは`<form>`タグで指定)  
data.......サーバに送信するデータ  
callback...送信後に呼び出される関数  
type.......callbackの引数の形式('json','text','xml','html','script')で指定
### trigger('click')
`trigger('click')`はaタグのリンクのクリックには使えない。
### .on('click')
後から動的に追加された内容のクリックイベントは`.on`を使う。  
[参考ページ](http://runble1.com/jquery-on-click/)
