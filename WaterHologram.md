# 水中ホログラム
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

### 1. Blenderで魚のモデリング＆アニメーションを作る。
[![Image from Gyazo](https://i.gyazo.com/e6477f51568c9f25bc947c2a9b3acba2.png)](https://gyazo.com/e6477f51568c9f25bc947c2a9b3acba2)

モデリングやアニメーションに関しては経験があったので苦は特になかったです。<br>
なおローポリゴンで動物のモデリングをするときは、「[Time Locker](https://itunes.apple.com/jp/app/time-locker-shooter/id1114692553?mt=8)」というゲームの作者otsuka氏の以下のツイートが役立ちます。<br>
※植物を作るのには不向きです<br>
【[挫折した人でもできるかもしれない3Dモデリング（ローポリ）](https://twitter.com/otsuka_game/status/915371448776007680)】

<img src="https://i.gyazo.com/821864779a06e0aeab3fadf4bf98cb3b.gif" width="480px" height="270px"><br>
モデルができたら、Unityに取り込めるようにfbx形式でエクスポートします。

### 2. 作ったモデルをUnityに取り込み、ホログラム用の映像に変換
[![Image from Gyazo](https://i.gyazo.com/71ff64fc3f1f395102d2a31edde78b0f.gif)](https://gyazo.com/71ff64fc3f1f395102d2a31edde78b0f)<br>
図の左側のように、インポートした3Dモデルの周り四方向にカメラを置いて、出力したのが右のものになります。<br>
これは以下の動画を参考にしました。<br>
【[Pepper's Ghost Hologram Pyramid Unity](https://www.youtube.com/watch?v=7AFRGV4mze8)】<br>
ただしこのままだと魚がアニメーションしていないので、Blenderで作ったアニメーションをUnity上でループさせるようにします。<br>
以下を参考にしました。<br>
【[【Unity開発】Animator Controllerまとめ 3Dユニティちゃん【ひよこエッセンス】](http://hiyotama.hatenablog.com/entry/2015/06/27/09000)】<br>
黄色い魚の方はなぜかうまくループできなかったため、ボツとしました。
