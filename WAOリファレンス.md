# WAOリファレンス

## 目次
- [はじめに](#hajimeni)
- 開発環境の構築
- WAOの基礎

#### データ登録（HTMLフォーム）
- [データの登録](#post)
- [データの更新](#patch)
- [データの削除](#delete)
- [ファイルの保存](#file-save)
- [ファイルの削除](#file-delete)

#### データ取得（クエリストリング）
- [データベースからの取得](#get)
- ファイル情報の取得

#### <a name="data_hyouji">データ表示（HTMLタグ属性）
- [データを表示する data-wao-bind属性](#data-wao-bind)
 - [パイプによってデータを加工する](#data-wao-bind_pipe)
- [属性値を設定する data-wao-bind-attribute属性](#data-wao-bind-attribute)
- [繰り返し処理する data-wao-iterator属性](#data-wao-iterator)
 - [data-wao-iteratorによる多重ループ](#data-wao-iterator_loop)
 - [兄弟要素の取り扱い](#data-wao-iterator_node)
- [GETパラメタを書き換える src/href/action/content属性](#bind-get-param)

#### データ暗号化
- [データを暗号化して登録・更新する](#encrypt)
- [暗号化したフィールドを検索条件にする](#encrypt_find)

#### その他の機能
- http-equiv="refresh"によるリダイレクト処理

### 開発手法
- ローカル環境でデータ表示を確認する方法

---

## <a name="hajimeni"></a>はじめに

WAO（ワオ）は動的なWEBサイトを動かすためのミドルウェアです。プログラミングレスでWEBアプリケーションを開発・製作できることを目標としています。プログラムを必要とする所謂フレームワークではなく、とは言えCMSのような定型的なサイトを作成するためのものでもない、その中間に位置するエンジンであり、開発ツールです。

#### 特徴
##### プログラミングレス
必要なファイルはHTMLだけです。WEBアプリケーションの基本動作、データを登録する・データを表示する、この２つの動作はHTMLの知識とWAOを利用する上での記述ルールさえ覚えれば簡単に作成することができます。データを登録するにはHTMLフォームを、データを表示するにはクエリストリングとHTMLタグの属性を使用します。この基本さえ理解すれば、記述ルールは直感的であるよう決められており「このタグにこのデータを表示したい」といった動作を即座に作成することが可能です。
##### スキームレス
データのやりとりはJSON形式に統一されているのでRDBのようにテーブル定義を行うなどデータベースの構築を行う必要がありません。HTMLファイルに記述さえすればデータは登録され、表示されます。
##### 開発環境不要
一般的な開発では必ず必要となる開発環境を用意する必要はありません。あなたが作成したHTMLがあなたのパソコンのブラウザで動作すれば、それだけでWEBアプリケーションの開発が可能になります。WAOはコアアーキテクトにJavascript(Node.js)を採用しており、フロントエンドとの親和性が高く作られています。サーバー上で動作するほとんどの機能をブラウザ上でシミュレーション動作できるようになっています。
#### 実は要らないものだらけ
WEBに限らず現在のシステム開発は冗長性が高く、不要なものが多すぎます。カスタマの要望を叶えようとエンジニアは無理をします。その結果、ちょっとずつの違いを「実装」するのに多くの時間と人とお金がかかります。

WAOが目指すのは、できる限り不要なものを排除して、最低限のことだけできるようにして、カスタマもエンジニアも幸せになる土台を作ることです。

#### これからWAOを利用する人へ
まだまだ開発途中のWAOですが、私たちはこれまでのエンジニア目線を捨て「あれがない」「これが不便だ」という前に、いまある仕組みでお客様に提案できるエンジニアになりたい、エンジニア像を変えたいと思っています。WAO開発にあたっては、今後機能を拡張していく中で「かゆいところに手が届く」ような汎用性は保ちつつ、個別の要望には対応しない、スタンダードなエンジンにするつもりです。そのためのフィードバックを頂ければ幸いです。ご意見・ご要望は`info_wao@ml.headwaters.co.jp`までお願いします。

---

## データ登録（HTMLフォーム）

### <a name="post"></a>データの登録

データベースにデータを登録するには、以下のルールでHTMLをコーディングします。
なお、wao v2.2では、複数レコードを一括で登録することはできません。

- formのmethod属性に__post__を指定します。

- POSTデータのname属性を___collection.property___の形式で指定します。

eventコレクションにデータを登録する例をあげます。

```html
<!DOCTYPE html>
<html><head><title>データを登録する</title></head>
<body>
<form method="post">
<input type="text" name="event.name">
<input type="submit">
</form>
</body></html>
```

id、_id、_createdDateは自動で付与されるフィールドです。
```
{ "_id" : ObjectId("5549e4cf9b265ca4328e4748"), "id" : "14309060631488892", "_createdDate" : 1430906063148, "name" : "BBQ" }
```

同一のフィールド名が複数存在する場合は、配列で登録されます。



[目次へ戻る](#%E7%9B%AE%E6%AC%A1)


### <a name="patch"></a>データの更新

データベースのデータを更新するには、以下のルールでHTMLをコーディングします。

1. formのmethod属性に__post__を指定します。

2. methodに___patch___を指定します。

3. 更新条件を指定します。

4. POSTデータのname属性を___collection.property___の形式で指定します。

eventコレクションのnameフィールドを更新する例をあげます。

```html
<!DOCTYPE html>
<html><head><title>データを更新する</title></head>
<body>
<form method="post">
<input type="text" name="event.name">
<input type="hidden" name="_DB._cond.event.id" value="14300578362951958">
<input type="hidden" name="_method" value="patch">
<input type="submit">
</form>
</body></html>
```

[目次へ戻る](#%E7%9B%AE%E6%AC%A1)

### <a name="delete"></a>データの削除

データベースのデータを削除するには、以下のルールでHTMLをコーディングします。

1. formのmethod属性に__post__を指定します。

2. methodに___delete___を指定します。

3. 削除条件を指定します。

eventコレクションのレコードを削除する例をあげます。

```html
<!DOCTYPE html>
<html><head><title>データを削除する</title></head>
<body>
<form method="post">
<input type="hidden" name="_DB._cond.event.id" value="14300578362951958">
<input type="hidden" name="_method" value="delete">
<input type="submit">
</form>
</body></html>
```

[目次へ戻る](#%E7%9B%AE%E6%AC%A1)

---

### <a name="file-save"></a>ファイルの保存

#### ファイルパスを指定したファイル保存

WAOアプリへファイルをPOSTすることで、ファイルをWAOアプリ内に保存することができます。POSTする際の形式は下記の通りです。

```
<form method="post" enctype="multipart/form-data">
    <input type="file" name="_FILE.{file_path}" />
    <input type="submit" value="送信" />
</form>
```

{file_path}部分にファイルを保存する先を入れます。POST先のURLはファイル保存先に影響しません。 ```/uploads/image.png``` にファイルを保存する場合下記のようにコーディングします。

```
<form method="post" enctype="multipart/form-data">
    <input type="file" name="_FILE./uploads/image.png" />
    <input type="submit" value="送信" />
</form>
```

#### ディレクトリパスを指定したファイル保存

ファイルの保存先にディレクトリを指定した場合、ファイルのSHA1ハッシュ値をファイル名として、ディレクトリ以下にファイルが保存されます。

[目次へ戻る](#%E7%9B%AE%E6%AC%A1)

---

### <a name="file-delete"></a>ファイルの削除



[目次へ戻る](#%E7%9B%AE%E6%AC%A1)

---

### <a name="file-delete"></a>ファイルの削除


[目次へ戻る](#%E7%9B%AE%E6%AC%A1)

---

## データ取得（クエリストリング）

### <a name="get"></a>データベースからの取得

- method属性は__get__とします。
- 検索条件はクエリストリングで指定し、パラメータ名は以下の形式とします。
```
[or__[{group_name}__]]{collection.field_name}[__{operand}]
```

指定可能な{operand}は、以下のとおりです。

|operand|解説|
|---|---|
|eq|指定された値に等しい|
|gt|指定された値よりも大きい|
|gte|指定された値以上|
|lt|指定された値よりも小さい|
|lte|指定された値以下|
|ne|指定された値と等しくない|
|in|指定された値のいずれかに一致|
|nin|指定された値のいずれにも一致しない|


クエリストリングで検索条件を指定し、データを取得する例をいくつかあげます。

データベースに以下のようなデータが登録されていたとします。

```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Jiro", gender: "m", blood_type: "B", weight: "400"} }
{ friends : { name: "Saburo", gender: "m", blood_type: "AB", weight: "350"} }
{ friends : { name: "Hanako", gender: "f", blood_type: "O", weight: "450"} }
{ friends : { name: "Kanako", gender: "f", blood_type: "A", weight: "400"} }
{ friends : { name: "Nanako", gender: "f", blood_type: "B", weight: "350"} }
```

friendsコレクションからnameが"Taro"のレコードを抽出します。
{operand}省略時は、__eq__が指定されたものと判断します。
```
?friends.name=Taro
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
```

friendsコレクションからweightが400より大きいレコードを抽出します。
```
?friends.weight__gt=400
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Hanako", gender: "f", blood_type: "O", weight: "450"} }
```

inとninは、同一のパラメータ名で複数の条件を指定することになります。
friendsのblood_typeが"A"または"B"のレコードを抽出します。
```
?friends.blood_type=A&friends.blood_type=B
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Jiro", gender: "m", blood_type: "B", weight: "400"} }
{ friends : { name: "Kanako", gender: "f", blood_type: "A", weight: "400"} }
{ friends : { name: "Nanako", gender: "f", blood_type: "B", weight: "350"} }
```

複数の条件を指定することも可能です。
friendsコレクションのweightが400以上、かつ、genderが"m"のレコードを抽出します。
```
?friends.weight__gte=400&friends.gender=m
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Jiro", gender: "m", blood_type: "B", weight: "400"} }
```

1つのフィールドに対して複数の条件を指定することも可能です。
friendsコレクションのweightが400以上、かつ、450より小さいレコードを抽出します。
```
?friends.weight__gte=400&friends.weight__lt=450
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Hanako", gender: "f", blood_type: "O", weight: "450"} }
```

[or__[{group_name}__]]を指定することで、複数の条件式を組み合わせたより複雑な検索条件を指定できます。

friendsコレクションのgenderが"f"または、weightが450以上のレコードを抽出します。
```
?or__friends.gender=f&or__friends.weight__gte=450
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Saburo", gender: "m", blood_type: "AB", weight: "350"} }
{ friends : { name: "Hanako", gender: "f", blood_type: "O", weight: "450"} }
{ friends : { name: "Kanako", gender: "f", blood_type: "A", weight: "400"} }
{ friends : { name: "Nanako", gender: "f", blood_type: "B", weight: "350"} }
```

group_nameは、組み合わせをグルーピングしたい場合に指定します。
friendsコレクションのblood_typeが"A"または"B"、かつ、weightが450以上または350以下のレコードを抽出します。
```
?or__g1__friends.blood_type=A&or__g1__friends.blood_type=B&or__g2__friends.weight__gte=450&or__g2__friends.weight__lte=350
```
```javascript
{ friends : { name: "Taro", gender: "m", blood_type: "A", weight: "450"} }
{ friends : { name: "Nanako", gender: "f", blood_type: "B", weight: "350"} }
```

[目次へ戻る](#%E7%9B%AE%E6%AC%A1)


---

## データ表示（HTMLタグ属性）

### <a name="data-wao-bind"></a>データを表示する data-wao-bind属性

取得したデータをHTML上に表示させるには、対象のタグにdata-wao-bind属性を指定します。
```html
<div data-wao-bind="collection.property">この文字列は置き換えられます</div>
```
|書式|解説|
|---|---|
|___collection.property___|表示する対象のデータを___コレクション名.プロパティ名___の形式で指定します。|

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

#### <a name="data-wao-bind_pipe"></a>パイプによってデータを加工する

data-wao-bind属性で参照した値は**パイプ**という機能によって、その値を加工または変換することができます。

```html
<div data-wao-bind="collection.property|pipeName">この文字列は置き換えられます</div>
```

|書式|解説|
|---|---|
|___pipeName___|値を変換するマッピングオブジェクト、または値を加工するjavascript関数を下記で説明するオブジェクトの___プロパティ名___で指定します。|

実行したい関数はjavascriptファイルに記述して、アプリケーションのベースディレクトリから辿って以下の位置に配置します。
```
/templates/_LOCAL/exec_at_server/
```
```javascript
if ($) {
  $.data($('html')[0], 'userdefine', {
    "mapperName": {
       "beforeValue": "afterValue",
       "beforeValue2": "afterValue2",
       "beforeValue3": "afterValue3"
    },
    "convertFunc": function(v, o) {
      // process
      return v;
    }
  });
}
```
**※この記述方法は直感的ではないため今後変更される可能性があります。**


[目次へ戻る](#data_hyouji)

---

### <a name="data-wao-bind-attribute"></a>属性値を設定する data-wao-bind-attribute属性

属性に値を設定することも可能です。class属性の値を変更してスタイルシートによって表示を変更する場合などに有効です。
```html
<div data-wao-bind-attribute="collection.property">属性名を指定して属性値を設定します</div>
```
|書式|解説|
|---|---|
|data-wao-bind-___attribute___|___data-wao-bind-___に続けて設定対象となる___属性名___を指定します。|
|___collection.property___|属性値に設定する対象のデータを___コレクション名.プロパティ名___の形式で指定します。|

data-wao-bindと併用することも可能です。
データベースから1件のデータを取得して、そのデータを属性値に指定する例をあげます。以下のURLにアクセスしたとします。
```
http://ホスト名:ポート番号/index.html?event.id=123
```
そして、上記のURLで内部的に取得できたJSONが以下だと仮定します。
```javascript
{ event: { id: 123, name: "忘年会" } }
```
このデータのid値をid属性に設定するためにはHTMLの任意のタグにdata-wao-bind-id属性を埋め込みます。

```html
<!DOCTYPE html>
<html><head><title>data-wao-bind-attributeの例</title></head>
<body>
<h1 data-wao-bind-id="event.id" data-wao-bind="event.name">イベント名称</h1>
</body></html>
```
この場合の出力結果は以下のとおりです。

```html
<!DOCTYPE html>
<html><head><title>data-wao-bind-attributeの例</title></head>
<body>
<h1 id="123">忘年会</h1>
</body></html>
```

[目次へ戻る](#data_hyouji)

---

### <a name="data-wao-iterator"></a>繰り返し処理する data-wao-iterator属性

データを繰り返し表示するには、繰り返したい要素全体の先頭タグにdata-wao-iterator属性を指定します。

```html
<ul>
  <li data-wao-iterator="collection" data-wao-bind="collection.property">この文字列は置き換えられます</li>
</ul>
```
|書式|解説|
|---|---|
|___collection___|繰り返し表示する対象のデータを___コレクション名___の形式で指定します。|

出力時にはdata-wao-iterator属性は削除されます。この属性情報がクライアントに出力されることはありません。
データベースから3件のデータを取得して、そのデータを表示させる例をあげます。以下のURLにアクセスしたとします。
```
http://ホスト名:ポート番号/index.html
```

このHTMLファイルの内容が以下のとおりだとします。
```html
<!DOCTYPE html>
<html><head><title>data-wao-iteratorの例</title></head>
<body>
<ul>
  <li data-wao-iterator="employee" data-wao-bind="employee.name">社員名</li>
</ul>
</body></html>
```

HTMLファイルではemployeeコレクションを指定している箇所があるので、GETパラメタで条件を指定しなくともemployeeデータの全件を取得します。取得できたJSONが以下だと仮定します。
```javascript
{ employee: [
  { name: "鈴木" },
  { name: "佐藤" },
  { name: "山田" }
] }
```

この場合の出力結果は以下のとおりとなります。
```html
<!DOCTYPE html>
<html><head><title>data-wao-iteratorの例</title></head>
<body>
<ul>
  <li>鈴木</li>
  <li>佐藤</li>
  <li>山田</li>
</ul>
</body></html>
```
#### <a name="data-wao-iterator_loop"></a>data-wao-iteratorによる多重ループ

data-wao-iteratorでは多重ループを処理することもできます。
データを表示させたいJSONの内容が入れ子に配列になっていれば
（添字を気にすることなく）項目名をドット(".")つなぎで指定するだけでOKです。

```javascript
{ division: [
  { name: "営業",
    employee: [
      { name: "鈴木" },
      { name: "佐藤" }
  ] },
  { name: "経理",
    employee: [
      { name: "山田" }
  ] }
] }
```

```html
<!DOCTYPE html>
<html><head><title>data-wao-iteratorの多重ループ例</title></head>
<body>
<ul>
  <li data-wao-iterator="division">
    <span data-wao-bind="division">部署名</span>
    <ul>
      <li data-wao-iterator="division.employee" data-wao-bind="division.employee.name">社員名</li>
    </ul>
  </li>
</ul>
</body></html>
```

この場合の出力結果は以下のとおりとなります。
```html
<!DOCTYPE html>
<html><head><title>data-wao-iteratorの多重ループ例</title></head>
<body>
<ul>
  <li>
    <span>営業</span>
    <ul>
      <li>鈴木</li>
      <li>佐藤</li>
    </ul>
  </li>
  <li>
    <span>経理</span>
    <ul>
      <li>山田</li>
    </ul>
  </li>
</ul>
</body></html>
```

#### <a name="data-wao-iterator_node"></a>兄弟要素の取り扱い

WAOはHTMLファイルで見たままにWEBアプリケーションが動作することを目指しています。
そのため、一覧画面など静的HTMLファイルの状態では複数件のダミーデータが含まれることを想定して
data-wao-iterator属性が含まれるタグと同じレベルで自身よりも後のタグを自動的に削除します。

```html
<!DOCTYPE html>
<html><head><title>兄弟要素の取り扱い</title></head>
<body>
<ul>
  <li>この要素は残ります</li>
  <li data-wao-iterator="employee" data-wao-bind="employee.name">社員名</li>
  <li>この要素は削除されます1</li>
  <li>この要素は削除されます2</li>
  <li>この要素は削除されます3</li>
</ul>
</body></html>
```

出力されるHTMLは以下のとおりです。

```html
<!DOCTYPE html>
<html><head><title>兄弟要素の取り扱い</title></head>
<body>
<ul>
  <li>この要素は残ります</li>
  <li>鈴木</li>
  <li>佐藤</li>
  <li>山田</li>
</ul>
</body></html>
```

ただし、削除対象となるタグにWAO用の属性が指定されている場合は、そのタグは削除されません。
ただ単にそのタグを残したい場合はdata-wao属性にkeepという値を設定します。

**※現時点で対応しているのはdata-wao-bind属性とdata-wao属性(keep値指定時のみ）です。それ以外は削除されます。**

```html
<!DOCTYPE html>
<html><head><title>兄弟要素の取り扱い</title></head>
<body>
<ul>
  <li data-wao-iterator="employee" data-wao-bind="employee.name">社員名</li>
  <li>この要素は削除されます</li>
  <li data-wao="keep">この要素は残ります</li>
  <li data-wao-bind="division">この内容は書き換えられます</li>
</ul>
</body></html>
```
出力されるHTMLは以下のとおりです。

```html
<!DOCTYPE html>
<html><head><title>兄弟要素の取り扱い</title></head>
<body>
<ul>
  <li>鈴木</li>
  <li>佐藤</li>
  <li>山田</li>
  <li>この要素は残ります</li>
  <li>営業</li>
</ul>
</body></html>
```

[目次へ戻る](#data_hyouji)

---

### <a name="bind-get-param"></a>GETパラメタを書き換える src/href/action/content属性

一覧画面から詳細画面へ移動するためのURL生成など、GETパラメタの値を変更したい場合に利用します。
data-wao-bind-src属性を指定することでも実現可能ですがその場合の指定方法は煩雑になるので、
本方法がの方がより直感的に記述することができます。
静的HTMLで動作確認する場合にも、画面遷移（特にURL）を忠実に再現できるため便利です。

```html
<a href="index.html?collection.property=">リンク</a>
```
|書式|解説|
|---|---|
|___collection.property___|指定値を書き換えたいGETパラメタの___パラメタ名___だけを指定します。すでに値が指定されている場合、この機能は動作しません。|

```
http://ホスト名:ポート番号/list.html
```
このHTMLファイルの内容が以下のとおりだとします。
```html
<!DOCTYPE html>
<html><head><title>GETパラメタを書き換える</title></head>
<body>
<ul>
  <li data-wao-iterator="employee">
    <a href="detail.html?employee.id=" data-wao-bind="employee.name">社員名</a>
  </li>
</ul>
</body></html>
```

HTMLファイルではemployeeコレクションを指定している箇所があるので、GETパラメタで条件を指定しなくともemployeeデータの全件を取得します。取得できたJSONが以下だと仮定します。
```javascript
{ employee: [
  { id: 123,
    name: "鈴木" },
  { id: 456,
    name: "佐藤" },
  { id: 789,
    name: "山田" }
] }
```
この場合の出力結果は以下のとおりです。

```html
<!DOCTYPE html>
<html><head><title>GETパラメタを書き換える</title></head>
<body>
<ul>
  <li>
    <a href="detail.html?employee.id=123">鈴木</a>
  </li>
  <li>
    <a href="detail.html?employee.id=456">佐藤</a>
  </li>
  <li>
    <a href="detail.html?employee.id=789">山田</a>
  </li>
</ul>
</body></html>
```

[目次へ戻る](#data_hyouji)

---

## データ暗号化

### <a name="encrypt"></a>データを暗号化して登録・更新する
データを暗号化して登録・更新するには、name属性の___{collection.property}___の後ろに ```__enc```を付与します。

userコレクションのpassフィールドを暗号化する例を記します。
```html
<!DOCTYPE html>
<html><head><title>データを暗号化して登録する</title></head>
<body>
<form method="post">
<input type="text" name="user.user_id">
<input type="password" name="user.pass__enc">
<input type="submit">
</form>
</body></html>
```

### <a name="encrypt_find"></a>暗号化したフィールドを検索条件にする

暗号化したフィールドを検索条件に指定するには、パラメータ名を以下の形式で指定します。

```
[or__[{group_name}__]]{collection.field_name}[__{operand}][__enc]
```
userコレクションからuser_idが"admin"で、passが"pass123"のレコードを抽出する例

```
?user.user_id=admin&user.pass__enc=pass123
```
