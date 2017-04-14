## 出会ったコマンドたち
* [&&](http://itpro.nikkeibp.co.jp/article/COLUMN/20060224/230604/)  
    * 一つ目のコマンドが終わったら次のコマンドに移る。  
    * ダウンロードしたら解答してインストールとか一気にできる。  
* [||](http://itpro.nikkeibp.co.jp/article/COLUMN/20060227/230701/)  
    * 一つ目のコマンドが失敗したら二つ目に移る。  
* [unzip](http://itpro.nikkeibp.co.jp/article/COLUMN/20060227/230922/)  
    * zipを展開する。  
* [wget](http://itpro.nikkeibp.co.jp/article/COLUMN/20060228/230995/)  
    * サーバーからダウンロードする。  
* [apt-get](http://itpro.nikkeibp.co.jp/article/COLUMN/20060227/230709/)  
    * パッケージを取得してなんかする。
    * installとかupdateとか、オプションをつけて指定する。
    * -yをつけるとYes/Noを聞かれずに始まる。  
* [yum](http://itpro.nikkeibp.co.jp/article/COLUMN/20060228/230999/?rt=nocnt)  
    * 上とほぼ同じコマンド。ルーツが違う。(と言う程度の理解で大丈夫なはず)
* [svn](https://ja.osdn.net/svn/)
    * svn co <checkoutするリポジトリのURL>
        * 今いるディレクトリにリポジトリのコピーを持ってくる。
    * svn update
        * checkoutしたリポジトリの更新データを持ってきてくれる。
* [git](http://qiita.com/konweb/items/621722f67fdd8f86a017)
* [chmod](http://itpro.nikkeibp.co.jp/article/COLUMN/20060227/230728/?rt=nocnt)
    * ファイルやディレクトリのアクセス権を変更してくれる。
    * [細かい解説](http://motw.mods.jp/UNIX/chmod.html)
* [diff](http://webkaru.net/linux/command-diff/)
    * AとBの差分を出力する。
    * ``` diff A B ```
* [vcgencmd](http://qiita.com/neipia2/items/5f3f0e6fdb55e7164deb)
    * ``` vcgencmd measure_temp ``` でCPU温度がわかる。