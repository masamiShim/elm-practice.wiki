## Elm入門
Windows10Pro 64bit  
WebStorm

### まずは「Hello Elm」まで
* インストール  
[ここからインストーラ](https://guide.elm-lang.org/install.html)  

* elm init
作業ディレクトリで`elm init`

* 開発用Webサーバー立ち上げ  
`elm reactor` でサーバ立ち上がりを確認

* WebStorm設定  
以下やればエラー消える。
1. pluginのmarketplaceから「Elm」を検索してプラグインを入れる
2. ElmCompilerの設定。
3. elm.jsonのパスを通す

### まずは「Hello Elm」まで
```
import Html exposing (..)

hello = h1[] [text "hello"],
world = p [] [text"world"]

main = 
  div[] [ hello, world ]
```


#### 型宣言
```
type alias Name = String
type alias Age = Int
-- これがオブジェクト宣言
type alias Person = {name: Name, age: Age }
```

#### オブジェクト生成
```
hoge = {name: "hoge", age: "21"}
fuga = {name: "fuga", age: "25"}
```
#### DOM生成
-- 2引数を取得して連結させた文字列を持つtextを生成する
get_text x s = text(x++s)  

```
name_age x = 
  div [] [
     h1[] [get_text x.name ":"]
     h2[] [get_text x.age "歳"]
     hr[] []
  ]
```