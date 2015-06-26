## wao-signatureタグを設置して、署名キーと要求日付を取得できるようにする

```
<meta name="wao-signature-key" />
<meta name="wao-signature-timestamp" />
```
  ↓
```
<meta name="wao-signature-key" content="xxxxxxxxxxxxxxxxxxxxxx" />
<meta name="wao-signature-timestamp" content="20110909T233600Z\n" />
```

## 署名を作成する

```
var signature = WAO.sign(headers,  data);
```

## リクエストする

```javascript
var data = { name: "John", location: "Boston" };
var headers = {  };
var waoHeader = WAO.header(headers);
$.ajax({
  type: "POST",
  url: location.pathname,
  data: data,
  headers: waoHeader
});
```
