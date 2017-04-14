##HTMLとは
>HyperText Markup Languageとは、ウェブ上の文書を記述するためのマークアップ言語である。文章の中に記述することでさまざまな機能を記述設定することができる。  
>Webの基本機能となるハイパーテキストの機能を担っている。HTMLでマークアップされたドキュメントはほかのドキュメントへのハイパーリンクを設定できるハイパーテキストであり、画像・リスト・表などを表現する機能を持つ。この言語で記述された文書はコンテンツと呼ばれる。HTML文書の送受信にはHTTPが用いられるのが、一般的である。
[Wikipediaより](https://ja.wikipedia.org/wiki/HyperText_Markup_Language)  
  
* ここではHTMLと一緒に、JavaScriptも載せます。基本的に<>とか使ってるのがHTMLです。
##調べた関数とか色々
* [[addEventListener]]
* [[コメントアウト]]
* [setInterval](https://techacademy.jp/magazine/5537)
    * 一定時間ごとに関数を実行
    * ``` setInterval(function , ms) ```
* [setTimeout](https://techacademy.jp/magazine/5537)
    * 一定時間後に関数を実行
    * ``` setTimeout(function , ms) ```
* [callback](http://qiita.com/39_isao/items/68b3faf8897cbb343d8f)
    * ある関数Aの引数に関数Bを書くと、Aが実行された後に、Aの中でBが実行される。難しい...
* [return](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Statements/return)
    * C言語と同じ。これは簡単。
* [reload](http://www.htmq.com/js/location_reload.shtml)
    * ページをリロードする。
* [this](http://qiita.com/takeharu/items/9935ce476a17d6258e27)
    * メソッドの呼び出し。リンク先がわかりやすい。
* [即時関数](http://qiita.com/katsukii/items/cfe9fd968ba0db603b1e)
    * 定義したと同時に実行される関数。書き方色々。
    * [call](http://qiita.com/osakanafish/items/7c0240f195f36e66b101) とか。
* [?](http://www.ajaxtower.jp/js/ope/index14.html)
    * 条件演算子という。
    * ``` condition ? true : false ```
    * 条件式 ``` condition ``` が正であれば ``` true ``` が実行され、負であれば ``` false ``` が実行される。
* [delete](http://qiita.com/sh19910711/items/88d96eccd52993c6ef3d)
    * これも演算子。
    * オブジェクトのプロパティを削除するが、役に立つか不明。
    * [プロパティとは？](http://uhyohyo.net/javascript/11_4.html)
* [for](http://www.ituore.com/entry/javascript-for#for指定回数の繰り返し)
    * だいたいC言語とかと同じ。