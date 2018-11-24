# アプリの作り方
ApplicationManifest.xmlにアプリの情報、strings.xmlにデフォルトで使用する文字列を書く（strings-ja.xmlとした場合は日本、strings-en.xmlとすると日本以外の国で読み込まれる）。
各書き方についてはTestApplicationのリソースを参照したい。

メインに使うActivityクラスはListActivity、ModalActivity、CustomActivityのどれかの子クラスとして用いる。
デフォルトコンストラクタ（引数にApplicationManifestだけを取り、親クラスに渡す）もの、onCreate(Bundle bundle)、onStop(Response response)を最低限実装する必要がある。

新しいActivityの開始には同様のクラスを作り、Activity#start(Player, Map<String, String>)を用いる。第二引数は文字列ファイルであり、メインクラスで取得できるBundle#getStrings()ないしはStringLoader#load(InputStream)で生成できる。

CustomActivityでの各要素の配置方法はNukkitFormAPIと同様。

レスポンスは各アクティビティのonStop(Response)をオーバーライドすることで取得でき、アクティビティにそれぞれ対応したListResponse、CustomResponse、ModalResponseが用意されているので、適宜キャストして用いたい。

net.comorevi.cphone.cphone.data.StringsData.stringsをstaticインポートすることで、あらかじめCPhoneで用意されている文字列（例：しふぉん名[cphone_name]）などが用意されている。

各アクティビティでの言語はBundle#getString(String name)で取得できる。文字列は前述の通りxmlで記述する。（ハードコーディングでも可。）