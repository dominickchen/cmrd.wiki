# 5W1H
## What
#### この作品について
水中にホログラムが浮いているように見せかけるために、透明の板で囲んだ空間に魚を浮かせ、その空間に釣り糸を垂らすことでホログラムの魚を釣ることができるようにする、という作品です。<br>
[![Image from Gyazo](https://i.gyazo.com/f314d8bde13826065da16557a05caeb8.png)](https://gyazo.com/f314d8bde13826065da16557a05caeb8)

#### ホログラムについて
映像を立体的に空中に浮かべることが可能な「映像の表示手法」の一つ。<br>
本来は映像の表示手法である以上に、立体的に映像を記録する技術を指します。<br>
今回作成するのは厳密にはホログラムではなく、擬似ホログラム、ペッパーズ・ゴーストです。<br>
ペッパーズ・ゴーストとは、手品に用いられる視覚トリックの一種で、以下の画像のように床面の映像を投影面に反射させるような手法です。

## When
5/31〜7/19

## Where
33-3311教室

## Who

* 佐久間響子（3年）
* 石黒太一（4年）
* 中野綾（4年）
* 宮田泰盛（4年）

## Why

## How

基本的な擬似ホログラムの作り方については以下を参考にしました。<br>
【[スマホとCDケースで出来る3Dホログラム映像作ってみた](https://magnets.jp/etc/5798/)】

1. Blenderで魚のモデリング＆アニメーションを作る。
2. 作ったモデルをUnityに取り込み、ホログラム用の映像に変換
3. Arduinoで距離センサーを用い、釣り針と魚の距離を取得
4. センサーで取得した距離をもとに、Unity上で魚を動かす
5. Unityの実行画面を画面共有アプリでiPadにリアルタイム投影
6. iPadに写った画面を擬似ホログラム装置に反射させる

### 1. Blenderで魚のモデリング＆アニメーションを作る
[![Image from Gyazo](https://i.gyazo.com/e6477f51568c9f25bc947c2a9b3acba2.png)](https://gyazo.com/e6477f51568c9f25bc947c2a9b3acba2)

モデリングやアニメーションに関しては経験があったので苦は特になかったです。<br>
なおローポリゴンで動物のモデリングをするときは、「[Time Locker](https://itunes.apple.com/jp/app/time-locker-shooter/id1114692553?mt=8)」というゲームの作者otsuka氏の以下のツイートが役立ちます。<br>
※植物を作るのには不向きです<br>
【[挫折した人でもできるかもしれない3Dモデリング（ローポリ）](https://twitter.com/otsuka_game/status/915371448776007680)】

<img src="https://i.gyazo.com/821864779a06e0aeab3fadf4bf98cb3b.gif" width="480px" height="270px"><br>
モデルができたら、Unityに取り込めるようにfbx形式でエクスポートします。

### 2. 作ったモデルをUnityに取り込み、ホログラム用の映像に変換
[![Image from Gyazo](https://i.gyazo.com/91ded9d31cdcc718b4e3492f069b7c94.png)](https://gyazo.com/91ded9d31cdcc718b4e3492f069b7c94)<br>
図の左側のように、インポートした3Dモデルの周り四方向にカメラを置いて、出力したのが右のものになります。<br>
これは以下の動画を参考にしました。<br>
【[Pepper's Ghost Hologram Pyramid Unity](https://www.youtube.com/watch?v=7AFRGV4mze8)】<br>
ただしこのままだと魚がアニメーションしていないので、Blenderで作ったアニメーションをUnity上でループさせるようにします。<br>
以下を参考にしました。<br>
【[【Unity開発】Animator Controllerまとめ 3Dユニティちゃん【ひよこエッセンス】](http://hiyotama.hatenablog.com/entry/2015/06/27/09000)】<br>
黄色い魚の方はなぜかうまくループできなかったため、ボツとしました。

### 3. Arduinoで距離センサーを用い、釣り針と魚の距離を取得
[![Image from Gyazo](https://i.gyazo.com/c0f307e64e04ada450e5efb8a407044c.png)](https://gyazo.com/c0f307e64e04ada450e5efb8a407044c)<br>
※線と線をセロテープで繋いだだけという少々危険な配線のため、本来はブレッドボードを利用してください。<br>
ドミニク先生から[距離センサ](https://www.robotshop.com/jp/ja/sharp-gp2y0d805z0f-ir-range-sensor.html)とジャンパー線をお借りしました。Arduinoは所持していたMaruduino UNO R3（Arduinoの互換ボード）を利用しました。<br>
センサーで距離を取得してArduino上のシリアルモニタに表示させるだけであれば意外と簡単でした。以下のサイトを参考にしました。<br>
【[Arduino で測距センサーを試してみた！](https://makers-with-myson.blog.so-net.ne.jp/2014-03-03-1)】<br>
Arduinoの基本操作に関しては以下が参考になります。<br>
【[届いたら速やってみよう！ARDUINO（アルディーノ）入門編「HELLO WORLD」](http://share-lab.net/arduino-helloworld1)】

### 4. センサーで取得した距離をもとに、Unity上で魚を動かす
[![Image from Gyazo](https://i.gyazo.com/a1553075b60f1169b6eeda1e8984b2b6.png)](https://gyazo.com/a1553075b60f1169b6eeda1e8984b2b6)<br>
<p>UnityとArduinoを連携させるこの作業が一番の難関でした。無料で頑張ってやろうと思ったのですがどうしてもうまくいかなかったので（そもそもArduinoで取得できる値が数値ではなく文字列だったため、数値に変換しなければならなかった）、有料（$30）でUnity Asset StoreからUniduinoというAssetを購入したところUnityとArduinoの連携が格段に簡単になりました。</p>
<p><a href="http://korechi.hatenablog.com/entry/2016/04/25/121026">【Uniduinoを使ったUnityとArduinoの通信】</a>
→Uniduinoの使い方はこちら、<br>
<a href="http://takahi5.hatenablog.com/entry/2014/05/21/194122">【UnityのオブジェクトをArduinoと加速度センサで動してみる】</a>
→コードはこちらを参考にしました。</p>
<p>今回は上のリンクを改造して、センサーに釣り針が近づくと魚が釣り針に反応し、さらに一定の秒数以上センサーに近づけると魚が途中でビクッと大きく動き、そのタイミングでセンサーから離れると魚が釣れるというシステムを作りました。</p>
<p>具体的には、センサーで取得した値が200以上になったとき（釣竿と魚が近づいた状態）魚の角度を回転させると同時にiという値を増やし、iが950以上になったときに魚の回転角度を大きくして、値が1030になるまでにセンサーの値が200以下になる（釣竿と魚が離れた状態＝釣竿を引き上げる）と魚を上に移動させ釣り上がったような演出を加えました。iの値が950~1030ではない間にセンサーと魚が離れるとiの値がリセットされます。</p>
<p>コードは<a href="https://github.com/Maku459/Water_Hologram">ここ</a>にアップロードしてあります。</p>

### 5. Unityの実行画面を画面共有アプリでiPadにリアルタイム投影
[![Image from Gyazo](https://i.gyazo.com/d5b75569c1590c3697c452de7bc6687b.png)](https://gyazo.com/d5b75569c1590c3697c452de7bc6687b)
<p>今回はリアルタイムでプレイヤーの動きに合わせて動く映像をiPadで表示させる必要があったので、パソコン（Unity）の表示画面をiPadにリアルタイムで表示させられる無料アプリTeamViewerというものを利用しました。</p>
<p>使い方は非常に簡単で、パソコンとiPad両方にアプリをインストールした後、iPad側にパソコン側のアドレスとパスワードを入力するだけです。</p>
<p>iPad上での表示はパソコンの画面サイズにかなり依存します。MacとWindows両方で試しましたが、Macは若干横が短く縦が長いので、右側に空白ができてしまいます。今回はWindowsとiPad Proという組み合わせにしました。</p>
