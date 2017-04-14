## MJPEGとは
* Motion JPEGの略。
* JPEG画像をパラパラ漫画のように再生する動画形式のこと。
* それぞれのコマはJPEG形式で圧縮されるが、時間軸には何ら圧縮されていない。
* ファイルサイズは大きいが、エンコード、デコードの負荷が少ない。
* これをストリーミング配信するソフトがMJPEG-Streamer。
* [この通りやったら動いた] [Raspberry pi + Theta s + mjpg-streamerでストリーミング](http://unselectedkids.hatenablog.com/entry/2016/02/23/225647)

## 使い方
* 3つのライブラリが必要。
    * [libv4l-dev](https://packages.debian.org/ja/sid/libv4l-dev)
        * ライブラリビデオforLinux。
        * つまりカメラから映像を読み込み、変換などを行うライブラリ。
    * [libjpeg8-dev](https://packages.debian.org/ja/wheezy/libjpeg8-dev)
        * JPEGを処理してくれるらしい。なんだかようわからんが正直わかんなくても良さげ。
    * [imagemagick](https://packages.debian.org/ja/wheezy/imagemagick)
        * JPEG画像などの読み込み、変換、書き出しなどを行うライブラリ。