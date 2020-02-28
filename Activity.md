<hr>
CPhoneで表示する単一のフォームは「Activity（アクティビティ）」と呼ばれる単位で構成されており、ListActivity、ModalActivity、CustomActivityの三種類が存在します。これらはすべてActivityBaseクラスの子クラスです。各アプリケーションはこれらのいずれかを継承して実装していくことになります。
またActivityはライフサイクルを持ち、段階によってonStart()→onCreate(Bundle)→onPause()→onStop(Response)→onDestroy()の順で処理が進んでいきます。 
<hr> 
  
# ActivityBase
## onStart()
アプリケーションリストでアプリ名がクリックされた直後に呼ばれます。オーバーライドは任意です。  
## onCreate(Bundle)
アプリ名がクリックされてアプリが読み込まれた直後に呼ばれます。オーバーライドは**必須**です。  
## onPause()
何らかの操作によってアクティビティが終了した（xが押された、「送信」が押された、リストの項目が選択された等）後に呼ばれます。  オーバーライドは任意です。  
## onStop(Response)
アクティビティが終了してその結果を受信した後に呼ばれます。ActivityによってResponseの型は異なります。オーバーライドは**必須**です。
## onDestroy()
アクティビティが終了してオブジェクトが破棄される際に呼ばれます。オーバーライドは任意です。  
  
# ModalActivity
_extends ActivityBase_  
シンプルなテキストエリアと二つのボタンを持つアクティビティです。  
## setTitle(String)/get
上部に表示されるアクティビティのタイトルを設定します。  
## setContent(String)/get
テキストエリアに表示する内容を設定します。  
## setButton1Text(String)/get
上側のボタンのテキストを設定します。  
## setButton2Text(String)/get
下側のボタンのテキストを設定します。