
## 実装

### 設定

#### oauth.json

```json
{
  // OAuth v1.0
  "<providerName>" : {
   "version": "1.0a",
   "requestTokenURL": "",
   "accessTokenURL": "",
   "userAuthorizationURL": "",
   "consumerKey": "",
   "consumerSecret": "",
   "successURL": "",
   "failureURL": ""
  },

  // OAuth v2.0
  "<providerName>" : {
   "version": "2.0",
   "authorizationURL": "",
   "tokenURL": "",
   "clientID": "",
   "clientSecret": "",
   "scope": [],
   "successURL": "",
   "failureURL": ""
  }
}
```

### ログイン

#### HTML

```html
<a data-wao-bind-href="_0AUTH.<providerName>.loginURL" >Facebookでログイン</a>
```

### ServiceProviderから受け取った情報を取得

```html
<!-- 使える情報はService Providerによる -->
<div data-wao-bind="_OAUTH.<providerName>.profile.name">名前</div>

<!-- アクセストークン -->
<div data-wao-bind="_OAUTH.<providerName>.accessToken"></div>
```
