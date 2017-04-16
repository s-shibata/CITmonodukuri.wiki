## Three.jsとは
* OpenGLでできることをWebで使えるようにするためのWebGLをJavaScriptで書けるようにしたやつ
* 今回はこれで3Dの球を作って、そこにTHETAの映像を貼り付ける
* [Three.js公式サイト](https://threejs.org/)
##環境構築とチュートリアル
* [これで動いた]　[デザイナー・ノンプログラマにおすすめしたいThree.jsのカンタン3D体験](https://liginc.co.jp/web/html-css/html/91988)
* [めっちゃ詳しい] [初心者でも絶対わかる、WebGLプログラミング](https://html5experts.jp/yomotsu/5225/)
* [これも結構よい] [three.jsで3DCGをお手軽に](http://coins-p.cs.tsukuba.ac.jp/blog/posts/2015-04-13-0032/)
* [Three.jsを使って、作ってみた](http://gupuru.hatenablog.jp/archive/category/Three.js)
##出会ったいろいろ
* [requestAnimationFrame](https://msdn.microsoft.com/ja-jp/library/hh920765(v=vs.85).aspx)
    * ブラウザの画面更新間隔に合わせて、アニメーションを動かしてくれる。
    * 正確な時間経過に合わせてアニメーションさせたい場合は、``` var delta = Math.min(timestamp - lastRender, 500); ```とか使う。
* [light](http://www.mwsoft.jp/programming/webgl/light.html)
    * いろいろあるのでリンク先を。
* [antialias](http://gupuru.hatenablog.jp/entry/2013/12/09/214901)
    * レンダラーオプション
    * 滑らかにしてくれるけど重くなる。
* [THREE.SphereGeometry](https://www56.atwiki.jp/threejs/pages/27.html)
    * 球体というか、正多角形の組合せ的な。分割数が多角形の角数。
    * ``` THREE.SphereGeometry ( radius, 経度分割数, 緯度分割数, phiStart, phiLength, thetaStart, thetaLength ) ```
* [scale](http://gupuru.hatenablog.jp/entry/2013/11/30/193940)
    * そのまんまの意味。各座標軸方向に等倍する。
    * ``` scale.set(x,y,z); ```
    * -1倍とかにすると裏表がひっくり返る。これで球体の内側にテクスチャが貼れる。
* mesh
    * geometry
        * 形のこと。Sphereとか。
    * [material](http://thirdjs.blog.fc2.com/blog-entry-7.html)
        * 表面のこと。
        * ``` THREE.MeshBasicMaterial ```   陰影がない。
        * ``` THREE.MeshLambertMaterial ``` 陰影がある。
        * ``` THREE.MeshPhongMaterial ```   陰影に加え、テカテカする。
* [rotation](http://gupuru.hatenablog.jp/entry/2013/11/27/214929)
    * 回転。
    * ``` オブジェクト名.rotation.set(x,y,z); ```
* [wrap](http://ginpro.winofsql.jp/article/353268524.html)
    * THREE.Textureのプロパティの一つ。
* [TextureLoader](http://cityjumperweb.com/2015/12/06/three-js-versions/)
    * 最近のバージョンで、 ``` THREE.ImageUtils.loadTexture ``` が ``` THREE.TextureLoader ``` になった。注意。
    * [テクスチャの説明](https://blog.sus-happy.net/three-js/)
* [dispose](http://qiita.com/yomotsu/items/7be847bf2fd08335e8b1)
    * キャッシュされたものを削除してくれるらしいが、役に立つか不明。
* [Detector.js](http://gupuru.hatenablog.jp/entry/2014/01/05/224813)
    * WebGL未サポートブラウザへの対応
* [【javascript】videoタグを使わずスマホで動画を自動再生できるライブラリ](http://kimagureneet.hatenablog.com/entry/2016/05/13/112851)
* [Three.jsで動画をテクスチャに指定する](http://qiita.com/edo_m18/items/b697cba36de168e8a608)
* UVマッピング
    * マッピングの方法を指定する。
    * 正直仕組みはわかんなくてOK。
    * [THETAのDualfisheye動画をThree.jsで表示してみた](http://qiita.com/mechamogera/items/b6eb59912748bbbd7e5d)
    * [THETA S のUSBライブストリーミングをブラウザで球面マップする](http://izmiz.hateblo.jp/entry/2016/01/18/221652)