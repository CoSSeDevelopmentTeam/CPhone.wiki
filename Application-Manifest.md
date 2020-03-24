# About ApplicationManifest
しふぉんアプリを作成する上で必ず書かなければならないもののひとつがApplicationManifest.xmlファイルです。このページでは具体的にどのようなことを書くか項目ごとに説明していきます。  
  
サンプルは[こちら](https://github.com/CoSSeDevelopmentTeam/CPhone/blob/master/src/main/resources/ApplicationManifest.xml)  
## ApplicationManifestで求められる項目
* title: アプリケーションの名前です。これはアプリケーションのJARファイルと同一である必要があります。
* version: アプリケーションのバージョンを設定します。
* mcbeVersion: アプリケーションを作成した時点でのマインクラフトBEのバージョンを記入します。
* main: メインアクティビティのパスを記入します。
* description: アプリケーションの説明を記入します。
* author: アプリケーションの製作者を記入します。
* icon: アプリケーションのアイコンのURLを記入します。
* initialize: アプリケーションのロード時に読み込むクラスを指定します（非推奨）。
* permission: どの権限のプレイヤーがアプリケーションを利用できるか設定します。
* price: アプリケーションの価格を設定します。
* isVisible: アプリ一覧にこのアプリケーションを表示するかどうかを指定します（true or false）。
* external-lang（任意）: 他の言語でのアプリ名・説明を記載します。
## 各項目の詳細
### title
アプリケーションの名前を入力します。これは必ずアプリケーションのJARファイルと同じ名前である必要があります。つまり、アプリケーションのJARファイルの名前にバージョン等が入っていると正常に動作しません。
Applicationタグの中に記載します。
### version
アプリケーションのバージョンを記入します。これは機能を把握する上で必要でありウェブサイトにも更新内容を掲載するため、開発者はアップデートを行った後必ずサーバー主に通知しアップデートとサイトの更新を要求してください。
### main
アプリケーションのメインアクティビティのパスを設定します。これはActivityタグの中に以下のように記載します。  
```xml
<activity>
    <name>MainActivity</name>
    <main>net.comorevi.cpapp.wallet.MainActivity</main>
</activity>  
```  

### description
アプリケーションの説明を記入してください。ここに書かれた説明文はしふぉん内でアプリを管理するAppMarketからユーザーが確認するものになります。
### author
アプリの主要開発者の名前を入力してください。ここに記載された内容はしふぉん内でアプリを管理するAppMarketからユーザーが確認するものになります。
### permission
どの権限を持ったユーザーがアプリケーションを利用できるか設定します。具体的には以下の通りの権限が用意されています。
* default: これは全ユーザーが利用可能かつ全てのユーザーのしふぉんに最初からインストールされるようにする値です。この値が設定されたアプリケーションはアンインストールできません。
* operator: オペレーター権限を持ったプレイヤーのみが利用できます。
* owner: サーバー主だけが利用できます。
* everyone: 全てのユーザーが利用でき、この値が設定されたアプリケーションはAppMarketアプリからインストール、またはアンインストールが可能です。
### external-lang
アプリを他の言語にも対応させる際のアプリの表示名と説明を記載します。これらは主にホームの「アプリ」とAppMarketアプリにて使用されます。なお、ユーザーが要求した言語がexternal-lang内にて記載されていない場合は、applicationタグ内の項目が優先して使用されます。  
```xml
<external-lang>
        <lang region="en">
            <title>SampleApp</title>
            <description>This is a Sample CPhone application.</description>
        </lang>
        <lang region="ja">
            <title>サンプルアプリ</title>
            <description>これはサンプルのしふぉんあぷりです。</description>
        </lang>
</external-lang>
```
