## 優先順位
優先順位はcritical、high、normal、lowの順番。  
batchサーバのworkerが空いていれば、優先度の高いものからキューを実行する。  
worker（別名プロセス）の受け口は2個ある。workerは2つある。  
2つのworkerがキューを実行する。  
ローカルではMACのサーバで実行。