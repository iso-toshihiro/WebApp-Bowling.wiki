### クラス

class属性で、要素に対してクラス名を付与できる。(単なる分類する上での名前)  
スタイルシートを適用する対象を分類できる。(スタイルシートのセレクタ)
```html
<p class="sample1">~</p>
```
hamlでは`.class`で記述する。
```haml
.sample1
```
一つの要素に複数のクラス名を指定することもできる。  
半角スペースで区切って記述。
```html
<p class="sample1 sample2 sample3">~</p>
```
hamlでは`.`で区切る。
```haml
.sample1.sample2.sample3
```

### id
hamlには`#`を用いて、idを省略して付与できる。
```haml
%div#sample
```
```html
<div id="sample"/>
```

### form要素
Railsにはform要素を生成するヘルパーメソッドとして、form_tagとform_forの２種類がある。  
form_forは特定のモデルに特化したformを作るメソッド  
form_tagは汎用的なformを作る為のメソッド  
参照：http://d.hatena.ne.jp/maeharin/20120811/p1


### ラベル要素
参考: http://www.tagindex.com/html_tag/form/label.html

## タグリファレンス

### `<span>`
`<span>`タグ自体は意味を持たない。  
`<span>`~`</span>`で囲んだ範囲をひと固まりにして、スタイルシートを適用する。  
同様に`<div>`も。  
`<span>`はインライン要素で、`<div>`はブロック要素。

## `<input>`
`<form>`で作成したフォーム中のフォーム部品(テキスト入力、実行ボタン等)を表示する。  
type属性で様々な部品を選択できる。  
type="file" ファイル選択  
type="text" テキスト入力欄

## 非表示
### visibility
```html
<div style="visibility:hidden">～</div> #非表示
<div style="visibility:visible">～</div>	 #表示
```
hamlでは
```haml
%div{style: 'visibility:hidden'}
```
これをjQueryで制御するためには
```js
$('CSSセレクタ').css('visibility', 'hidden');
$('CSSセレクタ').css('visibility', 'visible');
```
注意  
`visibility`ではタグは非表示になる。**タグの存在は消えない。**  
**タグのあった部分はそのまま残るので、レイアウトは変更されない！！**  
### display
```html
<div style="display:none">～</div> #非表示
<div style="display:">～</div>	 #表示
```
hamlでは
```haml
%div{style: 'display:none'}
```
これをjQueryで制御するためには
```js
$('CSSセレクタ').hide();
$('CSSセレクタ').show();
```
注意  
`display`ではタグの存在が消えたようになる。**タグの存在は消える。**  
**タグのあった部分は縮まって無くなるので、レイアウトは変更される！！** 
## メモ
```
%td.selected_file.actions
```
tdタグにselected_fileクラスとactionsクラスを指定している。