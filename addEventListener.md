##addEventListenerとは
* 加わったイベントを聞いてくれる関数である。
* もうちょっと言うと、指定したイベントが発生したら、ある関数を実行してくれる関数。
* ここでいうイベントとは、クリックされたとか、ページの読み込みが終わったとかである。

##使い方

```
#!javascript

addEventListener(type,function(){},false)
```

* 引数は3つ
    * イベントハンドラ…イベントタイプ。ここで指定したイベントが発生すると次の関数を実行する。
    * 関数…発生したイベントと同時に実行して欲しい関数。
    * イベントバブリング…親要素に実行したことを伝えるかどうかを、true/falseで指定する。だいたいfalse。  
* [JavaScript入門編 - イベント処理(2)](http://wp-p.info/tpl_rep.php?cat=js-biginner&fl=r17)

##調べたイベント
* DOMContentLoaded
    * ページがなんかええ感じに読み込み終わったら発生する。
    * [MDN | DOMContentLoaded](https://developer.mozilla.org/ja/docs/Web/Reference/Events/DOMContentLoaded)
    * [DOMContentLoaded周りの処理を詳しく調べてみました](http://qiita.com/mamo/items/ff336b5cc0a1a95e03a7)