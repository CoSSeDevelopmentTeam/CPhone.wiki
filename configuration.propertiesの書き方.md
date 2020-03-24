configuration.propertiesファイルはCPhoneにおける外部の設定ファイルです。このファイルは```/plugins/CPhone```内にあります。  
```properties
ApplicationSQL=${currentDir}/Applications.db
SQLClass=org.sqlite.JDBC
SQLEngine=sqlite
HomeText=おしらせはありません。
TriggerItemId=370
ServerOwner=Itsu01
```  

* HomeText CPhoneのホーム画面（開いたときの初期状態）に表示するテキストを指定します。
* TriggerItemId CPhoneを開くために持つアイテムを指定します。
* ServerOwner サーバー主の名前を指定します。
* ApplicationSQL データを保存するDBの場所を指定します。**(変更非推奨）**
* SQLClass SQLを扱うクラスを指定します。**(変更非推奨）**
* SQLEngine SQLエンジンを指定します。**(変更非推奨）**