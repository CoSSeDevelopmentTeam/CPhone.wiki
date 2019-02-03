# アプリの作り方
## 基本情報やデフォルトで使用する文字列の設定
ApplicationManifest.xmlにはアプリの情報、strings.xmlには文字列を書く（strings-ja.xmlとした場合は日本、strings-en.xmlとすると日本以外の国で読み込まれる）。
各書き方についてはTestApplicationのリソースを参照したい。
> 注意:ApplicationManifest.xmlで指定したアプリの名前と、.jarファイルの名前は同一のものにする必要がある

### 文字列の使用
設定した文字列は、下記AvtivityのonCleateの引数にあるBundle#getString("key")として使用することができる。
また、net.comorevi.cphone.cphone.data.StringsData.stringsをstaticインポートすることで、あらかじめCPhoneで用意されている文字列（例：しふぉん名[cphone_name]）などが用意されている。

## Activityについて
MainActivityクラスはListActivity、ModalActivity、CustomActivityのどれかの子クラスとして用いる。
デフォルトコンストラクタ（引数にApplicationManifestだけを取り、親クラスに渡す）もの、onCreate(Bundle bundle)、onStop(Response response)を最低限実装する必要がある。

### Initializerクラス
アプリ読み込み時に読み込まれるクラスで、Nukkitへのイベントリスナの設置、staticクラスの初期化などに用いる。

### 複数のActivityを使用する
新しいActivityの開始には同様のクラスを作り、Activity#start(Player, Map<String, String>)を用いる。第二引数は文字列ファイルであり、メインクラスで取得できるBundle#getStrings()ないしはStringLoader#load(InputStream)で生成できる。

CustomActivityでの各要素の配置方法はNukkitFormAPIと同様。

ActivityProcessor.startActivity(Player, String appName)でほかのアプリを開始することもできる。

### Activityのレスポンス
レスポンスは各アクティビティのonStop(Response)をオーバーライドすることで取得でき、アクティビティにそれぞれ対応したListResponse、CustomResponse、ModalResponseが用意されているので、適宜キャストして用いたい。

返り値にReturnType#ENDを指定した場合自動的にアプリケーションは終了しホームアクティビティへ戻る。また、アプリを終了せず次のアクティビティへ遷移する場合はReturnType#CONTINUEを指定する必要がある。

各アクティビティでの言語はBundle#getString(String name)で取得できる。文字列は前述の通りxmlで記述する。（ハードコーディングでも可。）

## バッググラウンド処理について
AbstractServiceクラスを継承したクラスを作り、ServiceManager#startServiceでサービスを開始することで、バックグラウンドでの処理をすることができる。

## Nukkitへのアクセス
### しふぉん操作中のPlayerオブジェクトの取得
`Bundle#getCPhone()#getPlayer()`
### CPhone(Nukkitプラグイン)のインスタンス取得
`SharingData#pluginInstance`
### Serverインスタンスを取得
`ShariingData#server`
### イベントリスナ
上記Initializerクラスの通り