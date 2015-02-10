# WAOリファレンス

## 目次
- [はじめに](#hajimeni)
- 開発環境の構築
- WAOの基礎

#### データ登録（HTMLフォーム）
- データの登録・更新
- データの削除
- ファイルの保存
- ファイルの削除

#### データ取得（クエリストリング）
- データベースからの取得
- ファイル情報の取得

#### <a name="data_hyouji">データ表示（HTMLタグ属性）
- [data-wao-bind](#data-wao-bind)
- data-wao-bind-attribute
- data-wao-iterator
- src, href, action

#### その他の機能
- http-equiv="refresh"によるリダイレクト処理

### 開発手法
- ローカル環境でデータ表示を確認する方法

---

## <a name="hajimeni">はじめに

## データ表示（HTMLタグ属性）
### data-wao-bind
取得したデータをHTML上に表示させるには、対象のタグにdata-wao-bind属性を指定します。
```html
<div data-wao-bind="collection.property">この文字列は置き換えられます</div>
```
_collection.property_ ： 表示する対象のデータを___コレクション名.プロパティ名___の形式で指定します。

出力時にはdata-wao-bind属性は削除されます。この属性情報がクライアントに出力されることはありません。
データベースから1件のデータを取得して、そのデータを表示させる例をあげます。以下のURLにアクセスしたとします。
```
http://ホスト名:ポート番号/index.html?event.id=123
```
そして、上記のURLで内部的に取得できたJSONが以下だと仮定します。
```javascript
{ event: { id: 123, name: "忘年会" } }
```
このデータを表示するためにはHTMLの任意のタグに以下の属性を埋め込みます。

```html
<!DOCTYPE html>
<html><head><title>data-wao-bindの例</title></head>
<body>
<h1 data-wao-bind="event.name">イベント名称</h1>
</body></html>
```
この場合の出力結果は以下のとおりです。

```html
<!DOCTYPE html>
<html><head><title>data-wao-bindの例</title></head>
<body>
<h1>忘年会</h1>
</body></html>
```

[目次へ戻る](#data_hyouji)
