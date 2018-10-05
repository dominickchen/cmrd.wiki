# はじめに

[Node-RED](https://nodered.org/)を使って、３つのウェブアプリケーションを作りました。
Node-REDは、ビジュアルプログラミングツールなので、短期間で簡単なプロトタイプを作ることができます。

## 作例紹介
[実験①Node-REDでTwitterの感情分析＆自然言語処理を行う](./grad-ogawa-2018#node-red%E3%81%A7twitter%E3%81%AE%E6%84%9F%E6%83%85%E5%88%86%E6%9E%90%E8%87%AA%E7%84%B6%E8%A8%80%E8%AA%9E%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)

[実験②Node-REDでSPIREの測定結果を定期的にSlackに投稿する](./grad-ogawa-2018#node-red%E3%81%A7spire%E3%81%AE%E6%B8%AC%E5%AE%9A%E7%B5%90%E6%9E%9C%E3%82%92%E5%AE%9A%E6%9C%9F%E7%9A%84%E3%81%ABslack%E3%81%AB%E6%8A%95%E7%A8%BF%E3%81%99%E3%82%8B)

[実験③Node-REDでアイトラッキングツールを使ってツイートする](./grad-ogawa-2018#node-red%E3%81%A7%E3%82%A2%E3%82%A4%E3%83%88%E3%83%A9%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E3%83%84%E3%83%BC%E3%83%AB%E3%82%92%E4%BD%BF%E3%81%A3%E3%81%A6%E3%83%84%E3%82%A4%E3%83%BC%E3%83%88%E3%81%99%E3%82%8B)

## 事前準備
事前準備としてNode-REDのインストールと各サービスのAPIキーの取得を行います。
詳しい手順は「Google Cloud API　使い方」などで調べると簡単に出てくるので、そちらを参考にしてください。
一応、参考にしたサイトのいくつかを各項目下部に貼っています。

### Node-REDのインストール
ローカルのNode.js環境で使用することも可能なのですが、今回紹介する３つのツールはBluemix（IBM社が提供するPaaS）のクラウド上で動かしています。各インストール方法は、日本のNode-REDコミュニティの[Node-RED日本ユーザ会](https://nodered.jp/)のサイトを参照してください。
#### ・ローカルへのインストール
[https://nodered.jp/docs/getting-started/installation](https://nodered.jp/docs/getting-started/installation)
#### ・Bluemixへのインストール
[https://nodered.jp/docs/platforms/bluemix](https://nodered.jp/docs/platforms/bluemix)


## フローのインポート
以下のJSONファイルの内容をNode-REDにインポートして使うことが可能です。
[https://github.com/kyo-ogawa/undergrad](https://github.com/kyo-ogawa/undergrad)

①メニューの「読み込み」＞「クリップボード」をクリックします。
<img src="./img/clip.jpg" width="300px">

②コピーしたJSONファイルを張り付けて読み込むことで3つのノードが機能するようになります。
<img src="./img/clip2.jpg" width="400px">

## 参考図書
![](https://images-fe.ssl-images-amazon.com/images/I/51RZODzm3qL._AC_US300_FMwebp_QL65_.jpg)

はじめてのNode‐RED (I・O BOOKS) 
Node‐REDユーザーグループジャパン 
http://amzn.asia/d/edvxunZ


# ①Node-REDでTwitterの感情分析＆自然言語処理を行う

[Node-RED](https://nodered.org/)を使って、ツイートの感情分析を行い、同時に自然言語処理を行って関連キーワードのタイムラインを表示するウェブアプリケーションを作ってみました。



## 概要

<img src="./img/jikken_001.gif">

## 事前準備

### Google Cloud APIキー取得（実験①で使用）
[Google Natural Language API](https://cloud.google.com/)を使った感情解析と自然言語処理を行うためにAPIキーを発行します。    
（参考）  
[Natural Language API の基本(公式)](https://cloud.google.com/natural-language/docs/basics?hl=ja)  
[Googleクラウド自然言語APIを使ってみた](https://qiita.com/howdy39/items/a1aef86fef1ce1b6d778)

### Twitter APIキー取得（実験①と③で使用）
[developer.twitter.com](developer.twitter.com)で開発者アカウントを登録する必要があります。（2018年8月時点）  
登録完了後、[https://apps.twitter.com/](https://apps.twitter.com/)へアクセスし、アプリを作成します。  
（参考）  
[Twitterの公式ブログ](https://blog.twitter.com/developer/ja_jp/topics/tools/2018/jp-new-developer-requirements-to-protect-our-platform.html)  
[Twitter のAPIキーの取得方法が変わった](https://qiita.com/y_ishihara/items/501bb6fddc785a56780e)

### webhookでIFTTTに接続（実験①と②と③で使用）
トリガーを「webhook」にしてイベント名を設定、アクションを「Google Drive spreadsheet」→「Add row to spreadsheet」に設定します。  
設定完了後、[Webhoooksのサービス説明画面](https://ifttt.com/maker_webhooks)＞「Documentation」からkeyを確認できます。


```https://maker.ifttt.com/trigger/{イベント名}/with/key/{トークン}```
がリクエストのURIになります。  
（参考）  
[IFTTTのWebhooksのURI](https://sussan-po.com/2017/09/03/ifttt-webhooks-uri/)

## フロー図の説明
![](./img/1_1.jpg)

### ①メインページ
<img src="./img/1_2_1.jpg" width="800px">

http inノードとhttp outノードを結ぶことで、HTTPリクエストを行うフローが作れます。  
templateノードを挟んでHTML・CSS・Javascriptを記述することで  
特定のURLにアクセスすると、ブラウザにサイトを表示するHTTPリクエストをNode-REDが行います。  

ここでは、「サイトドメイン名/main」がサイトURLになるようにしています。  
サイト全体のCSSフレームワークには[Material Design Lite](https://getmdl.io/)を、感情分析のグラフ作成には[d3.js](https://d3js.org/)を使用しています。


### ②感情分析API
<img src="./img/1_2_2.jpg" width="800px">

ツイートを書き込み、ボタンを押すと、/searchにアクセスするようにしています。  
/searchにアクセスされたら、ユーザーが入力したテキストデータを受け取り、各種APIにPOSTするためのJSONを生成します。  
Google Clouds API（感情分析）にリクエストを送信し、返ってきたJSONデータを感情の種類で判別して整理します。  
整理したデータを一度ページに表示させるために、http outノードで返します。

### ③自然言語処理API
<img src="./img/1_2_3.jpg" width="800px">

引き続き、Google Clouds API（エンティティ分析）にリクエストを送信し、テキスト内に含まれる単語を抽出し、キーワードを取得します。

### ④画像検索API
<img src="./img/1_2_4.jpg" width="800px">

ノードの接続のみでWhile文を実現しています。  
エンティティ分析で取得したキーワードを、それぞれGoogle画像検索APIに送信し、キーワードに最も関連する画像を1枚ずつ取得します。


### ⑤TwitterAPI
<img src="./img/1_2_5.jpg" width="800px">

さらにエンティティ分析で取得したキーワードをTwitter APIに送信し、タイムラインを取得し、websocket outノードでWEBページに表示させます。

```https://api.twitter.com/1.1/search/tweets.json?q={{query}}&result_type=popular&count=30```

各パラメータは、「ｑ：検索キーワード」、「result_type：取得するツイートの種類（popular（人気ツイート）/recent（最新ツイート）/mixed（すべてのツイート））」、「count：検索結果の数」になっています。

### ⑥IFTTTに接続→いいね・RT・ツイートを行う。
<img src="./img/1_2_6.jpg" width="800px">

タイムライン表示後、「いいね」または「RT」のボタンが押されれば/callbackに、ツイートボタンが押されれば/callback2にアクセスするようになっています。  それぞれににアクセスされたら、IFTTTのWebhookのリクエストURIにPOSTで送信します。アクションとしてGooglesスプレッドシートへの書き込みが行われます。
<img src="./img/1_3.jpg" width="800px">

「値の変更」をトリガーにしたGoogle Apps Script（GAS）が動いて、いいねやRTが実行されます。ツイートに関してはNode-REDのTwitter outノードを利用しています。
#### （補足）GASでTwitterAPIを使う
<img src="./img/1_4.jpg" width="800px">

Node-REDでいいねやRTを自動で実行するためのノードは存在せず、簡単にTwitter APIを使う方法としてGASを使うことにしました。  TwitterAPIをたたくGASの使い方は以下のサイトを参考にしてください。

[GASでTwitterにツイートする（GASの準備偏）](https://cyuraharuto.com/gas-twitter-api-oauth-1/)
[Google Apps Script で Twitter を使ってみる](https://qiita.com/Ikanogo/items/1dce33c26559eac56a03)
[【GAS】TwitterAPIを使って自動いいねを実装する](https://note.mu/kujigoji929/n/ned52ac3133f6)

## その他参考サイト
[2分で実装！Node-REDで認証付きREST API呼び出し](https://qiita.com/zuhito/items/68143b767cebab4f88bc)

[BluemixとローカルサーチAPIで近くのお店の評判を分析してみる](https://qiita.com/sykmhmh/items/5dedfbb4d73dbc9487a1)

[目からウロコ！Node-REDのデザインパターン10選](https://qiita.com/zuhito/items/e9abfd6f1ba188f908ed)




# ②Node-REDでSPIREの測定結果を定期的にSlackに投稿する

Node-REDを使って、SPIRE APIからログを取り、その結果をSlackに投稿するウェブアプリケーションを作ってみました。


## 概要
<img src="./img/2_1.png">

## 事前準備

### Spire APIキー取得（実験②で使用）
[https://app.spire.io/signin](https://app.spire.io/signin)にログインすると
ホーム画面に表示されています。ログインIDとパスワードは、Spireとアプリを連携するときに作成したアカウントのものになります。


### tenor APIキー取得
GIF検索エンジンンの[tenor](https://tenor.com/)のAPIを使ってGIFアニメーションを取得します。
[tenor APIキーの登録ページ](https://tenor.com/developer/keyregistration)で使用目的等の項目を入力してAPIキーの発行を行います。 
登録が完了すると[ダッシュボードページ](https://tenor.com/developer/dashboard)にAPIキーが表示されています。

### webhookでIFTTTに接続（実験①と②と③で使用）
トリガーを「webhook」にしてイベント名を設定、アクションを「Google Drive spreadsheet」→「Add row to spreadsheet」に設定します。  
設定完了後、[Webhoooksのサービス説明画面](https://ifttt.com/maker_webhooks)＞「Documentation」からkeyを確認できます。

```https://maker.ifttt.com/trigger/{イベント名}/with/key/{トークン}```  
がリクエストのURIになります。

（参考）  
[IFTTTのWebhooksのURI](https://sussan-po.com/2017/09/03/ifttt-webhooks-uri/)

### slackのWebhook URL取得
GASを使ってslackに投稿するために、slackのWebhook URLを取得します。
（参考）  
[Slack Incoming Webhook URLの取得方法 - Qiita](https://qiita.com/kakiuchis/items/1d9ade2ef83709209dc4)

## フロー図の説明
![](./img/2_1.jpg)

### ①Spire API
<img src="./img/2_2_1.jpg" width="800px">  

```https://app.spire.io/api/v2/streaks?access_token={{token}}```

injectノードとhttp requestノードを使って一定間隔でSpire APIにリクエストを送信します。
msg.tokenにユーザーのそれぞれのspire APIキーを渡すようにしています。
APIに制限が明記されていないのですが念のため、1人ごとに15秒のdelayをかけて送信しています。
リクエスト送信が成功すると以下のようなJSONデータが返ってきます。
```
[  
  {  
    "type":"calm",  
    "start_at":1455593111,  
    "stop_at":1455593292,  
    "value":181,  
    "sub_value":14,   
    "original_type": "focus"  
  },  
  {  
    "type":"activity",  
    "start_at":1455583483,  
    "stop_at":1455583965,  
    "value":149,  
    "sub_value":38,   
    "original_type": ""  
  },  
  ...  
]
```

値が変化したときだけデータを送信するrbeノードという便利なノードを使って、更新された場合のみJSONデータを渡し、0番目の配列の"type"のみを保存して最新データとします。


### ②Tenor API
<img src="./img/2_2_2.jpg" width="800px">

tenor APIを使ってGIFを取得するために、検索に引っ掛かりやすいキーワードに変換します。（"calm"→「relaxed」、 "focus"→「focus」、 "tense"→「stressed」、 "sedentary"→「sitting alone」）
さらに、気持ちの変化があった場合にのみ通知を送りたいので、再びrbeノードに接続した後、tenor APIに以下のURIでリクエストを送信します。

```https://api.tenor.com/v1/random?q={検索キーワード}&key={APIキー}&limit=10```
ランダムで10件取得したのち、さらにランダムで1件のGIFアニメーションのみを取得するようにJavascriptを書いています。


### ③IFTTTでslackに送信
<img src="./img/2_2_3.jpg" width="800px">

①誰が（msg.token：spireAPIキー）②どんな気持ちで（msg.query：気持ちの種類）③どんなGIFアニメ（msg.number：GIFアニメのURL）だったのかの情報を
IFTTTのWebhookのリクエストURIに送信し、スプレッドシートに記述させます。
そして、「値の変更」をトリガーにして以下のGASを実行させます。

```
function postgif() {
		var mySheet = SpreadsheetApp.getActive(); //シートを取得
		var sheet = mySheet.getSheets()[0]; //1枚目のシートを取得
        var lastRow = sheet.getLastRow();//最終行取得
  　　　 var userImage = sheet.getRange(lastRow, 3).getValue();//GIFアニメURL取得
        var userId = sheet.getRange(lastRow, 6).getValue();//slackユーザーID取得
        var userName = sheet.getRange(lastRow, 7).getValue();//ユーザー名取得
        var userStatus = sheet.getRange(lastRow, 8).getValue();//心理状態取得

    　　var postUrl = ""; //slackのWebhook URL
    　　var text = '<@' + userId + '>'　+ userName + '、' + userStatus + '\n' + userImage ;
    　　var jsonData = {
      　　"text": text,
      　　"link_names": 1,
    　　}; // POSTのパラメータ設定
    　　var payload = JSON.stringify(jsonData);
    　　var options = {
      　　"method": "post",
      　　"contentType": "application/json",
      　　"payload": payload,
    　　};
       
       UrlFetchApp.fetch(postUrl, options);
}
```




# ③Node-REDでアイトラッキングツールを使ってツイートする

Node-REDとアイトラッキング「Tobii Eye Tracker 4C」を使って、ツイートをするウェブアプリケーションを作ってみました。

## 概要

<img src="./img/3_1.gif">

## 事前準備

### Tobii Eye Tracker 4Cを準備
[Tobii Eye Tracker 4C](https://www.amazon.co.jp/Tobii-Eye-Tracker-Gaming-Peripheral/dp/B01MAWPMXQ)を用意して
使用するPCに設置、専用アプリケーションをインストール後キャリブレーションを行います。

### millmouseのインストール
アイトラッキングによりマウスを制御するためのフリーソフトウェアの[Mill Mouse](https://millmouse.wordpress.com/)をインストールします。

### Twitter APIキー取得（実験①と③で使用）
[developer.twitter.com](developer.twitter.com)で開発者アカウントを登録する必要があります。（2018年8月時点）  
登録完了後、[https://apps.twitter.com/](https://apps.twitter.com/)へアクセスし、アプリを作成します。  
（参考）  
[Twitterの公式ブログ](https://blog.twitter.com/developer/ja_jp/topics/tools/2018/jp-new-developer-requirements-to-protect-our-platform.html)  
[Twitter のAPIキーの取得方法が変わった](https://qiita.com/y_ishihara/items/501bb6fddc785a56780e)

### webhookでIFTTTに接続（実験①と②と③で使用）
トリガーを「webhook」にしてイベント名を設定、アクションを「Google Drive spreadsheet」→「Add row to spreadsheet」に設定します。  
設定完了後、[Webhoooksのサービス説明画面](https://ifttt.com/maker_webhooks)＞「Documentation」からkeyを確認できます。


```https://maker.ifttt.com/trigger/{イベント名}/with/key/{トークン}```
がリクエストのURIになります。  
（参考）  
[IFTTTのWebhooksのURI](https://sussan-po.com/2017/09/03/ifttt-webhooks-uri/)


## フロー図の説明
![](./img/3_1.jpg)

### ①メインページ
<img src="./img/3_2_1.jpg" width="800px">

[実験①](./grad-ogawa-2018#node-red%E3%81%A7twitter%E3%81%AE%E6%84%9F%E6%83%85%E5%88%86%E6%9E%90%E8%87%AA%E7%84%B6%E8%A8%80%E8%AA%9E%E5%87%A6%E7%90%86%E3%82%92%E8%A1%8C%E3%81%86)と同様に、http inノードとhttp out、templateノードを使用して  
「サイトドメイン名/main2」でwebページが表示されるようにしています。

### ②Twitter API
<img src="./img/3_2_2.jpg" width="800px">

検索キーワードを入力すると、/getUserTweetsにアクセスするようにしています。
/getUserTweetsにアクセスされたら、ユーザーが入力したテキストデータを受け取り、Twitter APIに送信し、タイムラインを取得します。

### ③IFTTT接続
<img src="./img/3_2_3.jpg" width="800px">

実験①と同様に、タイムライン表示後、「いいね」または「RT」のボタンが押されれば/callbackにアクセス→
IFTTTに送信→Googlesスプレッドシートへの書き込みが行われます。