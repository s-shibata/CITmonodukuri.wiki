##Node.jsとは
* サーバを立ててくれるJavaScriptらしい
* 立てたサーバにブラウザでアクセスすると、サーバからHTMLファイルがもらえて実行できる
* 起動するデバイス（今回はGearVR）にプログラムを保存しなくても、サーバにアクセスするだけで良いので便利
* つまりパソコンで書いたHTMLが、サーバ経由でiPhoneでもiPadでもすぐ実行できちゃう
* 今回はRaspberryPiでサーバを立てる予定
##環境構築
基本的に参考サイトの通りやりました。  
バージョンは安定版の中で一番新しかった`v6.9.4`。  
詳細は時間があるときに書きます。  
[参考]　[いまアツいJavaScript！ゼロから始めるNode.js入門〜5分で環境構築編〜](https://liginc.co.jp/web/programming/node-js/85318)
##使い方
1. ターミナル上で、実行させたいHTMLがあるディレクトリまで移動する
1. `http-server`と入力  
1. なんか出てくるアドレスに、使いたいデバイスのブラウザでアクセス  
1. `ctrl+c`で終了  
##うまく終了できなかったとき
* 次に起動するときに `Error: listen EADDRINUSE` とか表示されちゃう
* killコマンドを使って終了させる
* ↓こんな感じ

```
$ ps aux | grep node  
vagrant  14761  0.0  2.0 704016 38520 pts/0    Sl+  01:22   0:01 node app.js  
vagrant  15069  0.0  0.0 107456   908 pts/2    S+   01:59   0:00 grep --color=auto node  

$ sudo kill -9 14761  
$ node app.js  
```

 [参考] [node.js起動時エラー : Error: listen EADDRINUSE](http://qiita.com/kkam0907/items/65ceedbf3c71ae086838)