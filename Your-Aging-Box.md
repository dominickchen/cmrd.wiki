執筆 藤原奏人（ドミゼミB3）

# What
<a href="https://gyazo.com/c861e02a5e1da0df5144c1b5210939f1"><img src="https://i.gyazo.com/c861e02a5e1da0df5144c1b5210939f1.jpg" alt="Image from Gyazo" width="4126"/></a>

> 「この箱の中には、あなたのagingが込められています。」
> あなたにとってagingとはなんだろうか。この展示会では、テーマであるagingを様々な角度から捉えた作品が展示されている。あなたにとって初めて出会うagingや見慣れたaging、そして側にあるけれど普段はなかなか気づけないagingなど、ここに来たあなたはいろいろなagingと出会えるはず。そんな瞬きのような出会いの数々を、この箱は少しずつ大切に、１つ１つ集めてくれる。最後にそっと蓋を開けてみて。そこにはきっとあなただけのagingがあらわれる。

### 体験手順
1.（来場者が）展示来場時に受付で整理券を受け取る

2.展示を鑑賞する

3.退館時に受付に整理券を渡す

4.来場者自身が展示会場にいた時間を推察し、2つある時計のうち片方の針を回す

5.もう片方の時計の蓋を開ける

6.実際に来場者が展示会場にいた（整理券を受け取ってから返すまで）時間のぶん、時計が勝手に回りだす

7.予想と誤差を5分以内に納めるとオリジナルステッカーをプレゼント

# Who
* 飯塚里帆（橋田研B4）
* 栗本佳歩（ドミゼミB3）
* 小泉篤志（橋田研B3）
* 藤原奏人（ドミゼミB3）

# How
### 11月初旬 初期プロトタイプ
<a href="https://gyazo.com/0827be4becf58a641454ef773890565c"><img src="https://i.gyazo.com/0827be4becf58a641454ef773890565c.png" alt="Image from Gyazo" width="430"/></a>

_初期は「浦島太郎体験」をテーマにしており、玉手箱をイメージしていた。_

上述の通り「浦島太郎体験」をテーマとしていたため、玉手箱として箱を持ち運ぶことを想定していた。しかし、箱の持ち運びをさせたいことと運びやすさ（軽量化）の両立を実現できないことが問題であった。<br>
そこで、軽量化から一点、特別感のある外装や重厚感（持ち運びは大変だが、展示会場において特別な体験をしていると思わせること）に振り切ることで解決を試みた。玉手箱を持ち、浦島太郎の衣装を着せ、カメの展示ガイド役をつけ、最後に記念撮影を行うことで、満足感を高める案が満場一致で採決された。

### 11月中旬　
> 特別感のある外装や重厚感（持ち運びは大変だが、展示会場において特別な体験をしていると思わせること）に振り切ることで解決を試みた。玉手箱を持ち、浦島太郎の衣装を着せ、カメの展示ガイド役をつけ、最後に記念撮影を行うことで、満足感を高める案が満場一致で採決された。

**「それは違う気がする」**と橋田先生から一蹴される。ふりだしに戻る。

この時点で、時計を動かすプログラムは完成。

`int a = 2; `
`int b = 4; `
`int c = 1000; `
`bool isA = false; `
`const int pulse_time = 150; //コイルに電圧を与える時間 `

`void pulse_reverse() { `
 `if (isA) { `
 `digitalWrite(a, HIGH); `
 `delay(c-pulse_time); `
 `digitalWrite(a, LOW); `
 `delay(pulse_time); `
 `}  `
 `else { `
 `digitalWrite(b, HIGH); `
 `delay(c-pulse_time); `
 `digitalWrite(b, LOW); `
 `delay(pulse_time); `
 `} `
 `isA = !isA; `
`} `

`void pulse() { `
 `if (isA) { `
 `digitalWrite(a, HIGH); `
 `delay(pulse_time); `
 `digitalWrite(a, LOW); `
 `delay(c-pulse_time); `
 `}  `
 `else { `
 `digitalWrite(b, HIGH); `
 `delay(pulse_time); `
 `digitalWrite(b, LOW); `
 `delay(c-pulse_time); `
 `} `
 `isA = !isA; `
`} `

`void setup() { `
 `digitalWrite(a, LOW); `
 `digitalWrite(b, LOW); `
 `pinMode(a, OUTPUT); `
 `pinMode(b, OUTPUT); `
`} `

`void loop()  `
`{ `
 `pulse(); `
`}`

### 12月15日（展示前日） 外装制作

<blockquote class="twitter-tweet" data-lang="ja"><p lang="ja" dir="ltr">明日から展示なのにまだ作品が完成してないので作品完成までタイムアタックをしてます </p>&mdash; カナト (@jeenono11) <a href="https://twitter.com/jeenono11/status/1073596108515901440?ref_src=twsrc%5Etfw">2018年12月14日</a></blockquote>

[ライブ配信はこちら](https://twitter.com/jeenono11/status/1073596108515901440)

後半はほとんど寝ています。<br>
使用したものは<br>
＊ 丸型ホワイトボックス
＊ ステッカーシート
＊ デザインカッター

### 12月16日　展示本番
両日展示だったが、1日目はプログラムが予期せぬ動作をしてほとんど展示できなかった。<br>
2日目は、箱の持ち運びから整理券配布に切り替えスムーズな進行ができた。

<a href="https://gyazo.com/c5bdaf5bd151de36da72aec4ce3ffaa9"><img src="https://i.gyazo.com/c5bdaf5bd151de36da72aec4ce3ffaa9.jpg" alt="Image from Gyazo" width="2913"/></a>

_準備に追われる小泉くん_

<a href="https://gyazo.com/7d7aae7c8f14b7bc3cd940a742810bf0"><img src="https://i.gyazo.com/7d7aae7c8f14b7bc3cd940a742810bf0.jpg" alt="Image from Gyazo" width="3456"/></a>

_ステッカーを切り出す藤原くん_

# フィードバック
退場の流れに組み込まれた１コンテンツだったので、作品としてのフィードバックは少なめだった（かもしれない）。
* aging→時間経過→時計というのが意図として伝わりやすい
* 自分だけの体験、という感じがして面白い
* 自分の時間感覚が信じられなくなった
* （予想よりも実際の時間が長かったので）楽しい時を過ごせたのだと再認識できた
* 外装がかわいい
* 時計が動き出してから止まるまでのドキドキ感が楽しい
* 「展示の締めくくり」というのを印象づけてくれる

# 個人的な反省・良かった点など
* 外装制作の動き出しが遅かった
* 展示会場の下見をしていれば、もう少し会場に適応した形にできたかもしれない
* 即日で整理券作成など柔軟な対応ができた
* 分業の是非はあるが、橋田研とお互いの強みを生かした制作活動ができた
* ドミニクゼミ側の打ち上げがあることを知らず橋田研の打ち上げに行った