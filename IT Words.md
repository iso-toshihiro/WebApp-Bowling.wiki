### [YAML](Yaml)
データ構造やオブジェクトを文字列として表現するためのデータ形式の一つ。  
設定ファイルやデータの保存、交換によく用いられる。


### MIME TYPE
ファイルの形式は拡張子で判断されるが、WEBでは拡張子の他に、MIME TYPEで判断する。  
MIME TYPEは「タイプ名/サブタイプ名」の形式の文字列で記述される。  
WEBサーバとWEBブラウザではMIME TYPEでファイル形式を指定する。   

**例**

|ファイル形式　   | 拡張子 |MIME TYPE|
|---------------|-------|----------|
|テキスト	|.txt	 |text/plain|
|HTML文書	|.htm .html	|text/html|
|GIF画像         |.gif	|image/gif|
|JPEG画像	|.jpg .jpeg	|image/jpeg|
|Word文書	|.doc	|application/msword|
|PDF文書	        |.pdf	|application/pdf |

### コマンドラインツール
CUI(character user interface)上で実行するコマンド(ツール)。  
CUIは端末(Linux)とかターミナル(Mac)。  

### Thor
コマンドラインツールを簡単に作成できる支援ツール。  
CUIで実行できるコマンドを作成する。git、bundlerのようなもの。

### インスタンス
立てたサーバー（群）
### クーロン(cron)
スケジュールに基づいて、指定したコマンド、シェルスクリプトを自動実行する
### GC、ガーベジコレクション(garbage collection)
実行中のプログラムが使用しなくなったメモリやプログラム間の隙間のメモリを集めて、連続したメモリ領域を確保する技術。