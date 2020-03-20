# About string.xml
しふぉんは言語データを外部ファイルに記述することによって、各ユーザーのリージョン（地域）に合わせた言語表示ができます。もちろん表示するテキストをハードコーディングしてもよいですが、多言語に対応できない、コードが見にくくなるといった問題が発生してしまいます。

# strings.xmlのファイル名について
多言語に対応せずにテキストだけを分離したい場合には「strings.xml」が使用できますが、日本語、英語...など各言語にそれぞれに対応させるには以下の例のように名前を変更して記述する必要があります。  
### 例
- 日本語：strings-ja.xml  
- 英語: strings-en.xml  
- 中国語: strings-cn.xml  

上記のように、ISO-639にて定義された小文字の言語コード（詳しくは[こちら](http://otndnld.oracle.co.jp/document/products/wli/docs92/xref/xqisocodes.html#wp1252447)を参照）を使用することで様々な言語に対応できます。  
  
# 実際の記述例
```strings.xml
<?xml version="1.0" encoding="UTF-8" ?>
<strings>
    <string name="cphone_title">しふぉん</string>
    <string name="home_notification">おしらせ</string>
    <string name="home_close">§4閉じる</string>
    <string name="home_restartApp">§2アプリを再開</string>
    <string name="home_applications">アプリ</string>
    <string name="home_settings">設定</string>
</strings>```