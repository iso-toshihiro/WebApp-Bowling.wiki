* [[FAXネタ]]

## ステータスの値
active_enum.rbに記述されている

## PDFの処理（間違っているかも）
PDFにはメディアボックス(メディアサイズ)とクロップボックス(トリミングサイズ)が存在する。  
クロップボックスはAdobe Readerのプロパティで表示されるサイズ。  
ruby側（2-1の次へ）　mediabox  
W2P　cropbox  
ICA　cropbox  
で判定

## 送信してもよい環境
#### develop環境  
FAX送信 OK  
オン便 OK  