# ルールファイルについて
## 構造
以下に示すような4列のCSVで、各行に1つのルールを記述します。<br/>

> XA0001,Info,"//@*[contains(.,'OneWay')]",OneWayバインディングはデフォルト値です。
> XA0002,Info,"//@*[contains(.,'TargetNullValue')]",TargetNullValueは使用しないでください。
> XA0003,Warning,"//@*[contains(.,'FallbackValue')]",FallbackValueが不要な実装を検討してください。FallbackValueが必要なケースは例外発生のケースであり、例外によってパフォーマンス低下が懸念されます。
> XA0004,Error,"//@*[name(.)='Visibility'][.='Collapsed'][not(parent::*/@*[local-name(.)='Name'])]","Name属性が無いタグのVisibility属性に""Collapsed""が指定されています。このコントロールは表示されない可能性があります。"

表にすると、以下のようになります。<br />
CSVフォーマットの理解が足りない開発者は、Microsoft Excelで編集することをお勧めします。

ID|Level|XPath|Message
---|---|---|---
XA0001|Info|//@*[contains(.,'OneWay')]|OneWayバインディングはデフォルト値です。
XA0002|Info|//@*[contains(.,'TargetNullValue')]|TargetNullValueは使用しないでください。
XA0003|Warning|//@*[contains(.,'FallbackValue')]|FallbackValueが不要な実装を検討してください。FallbackValueが必要なケースは例外発生のケースであり、例外によってパフォーマンス低下が懸念されます。
XA0004|Error|//@*[name(.)='Visibility'][.='Collapsed'][not(parent::*/@*[local-name(.)='Name'])]|Name属性が無いタグのVisibility属性に"Collapsed"が指定されています。このコントロールは表示されない可能性があります。

### 詳細な仕様

- __改行__<br/>
" で囲んで改行を直接記述します。<br/>
Microsoftが公開しているCSV仕様と同様です。<br/>
このため、Microsoft Office Excelが出力するCSVは正しく読み込める一方で、KINGSOFT Spreadsheetsが出力するCSVは正しく読み込めないことがあります。
- __空行__<br/>
無視されます。
- __空行以外で値が4つ揃っていない行__<br/>
エラーとなります。
- __コメント__<br/>
CSVですので、コメント記法はありません。
- __ヘッダ__<br/>
CSVですので、ヘッダ記法はありません。
- __文字コード__<br/>
Shift_JISです。

## ID
IDは、ルールを特定するための値です。<br/>
自由な値を設定でき、重複しても動作上は問題ありません。<br/>
しかし、ルールが検出した際にメッセージに埋め込まれるため<br/>
一意となるように記述しておいたほうが検出元のルールを特定しやすくなります。

## Level
Levelは、ルールをグルーピングするための値をです。<br/>
ルールが検出した際の出力メッセージの表示順序を整理するために用いられます。<br/>
プロジェクト内で用意しているルールでは以下のLevelを使用しています。

Level|説明
---|---
Critical|動作に問題が出る致命的なエラー
Error|動作に影響が出る問題
Warning|一般的に不適切な設定
Info|一般的ではない設定
Default|省略可能な設定

## XPath
XPathは、ルールで検出するノードを特定する方法を指定します。<br/>
C#で対応しているXPath式が使用できます。<br/>
対象としたXMLファイル内で、XPathに一致するものの行・列数がメッセージとともに出力されます。<br/>

## Message
Messageは、ルールが検出した際に表示すべき文章を指定します。
