# 目次
・リンク集（成果物）<br>
・5W1H<br>
・苦戦したところ<br>
・反省<br>
# リンク集
ゼミ論文<br>
（12/13提出版）<br>
https://drive.google.com/open?id=1tSiRzEjOGTNBhLo1OdNXPfqlFlvTkMYZ<br>
（1/24ブラッシュアップ版）<br>
https://drive.google.com/open?id=1rpcX-kCA-9pDqhfphlOXlOITWxFCGa7r<br>
<br>
制作物トップページ<br>
（アンケートフォーム）<br>
http://infinityloops.xyz/tashiro/sikimei1.php<br>
（色名閲覧）<br>
http://infinityloops.xyz/tashiro/sikimeiserch.html<br>
（その他ページのリンク一覧）<br>
http://infinityloops.xyz/tashiro/

# 5W1H
## Who
田代天音(たしろあまね) ドミニクゼミ1期生
## Where
主に戸山キャンパス
## When
### A.制作物
アイデア出し：2018年5月～<br>
制作物決定：2018年10月末<br>
PHP学習：2018年11月上旬<br>
制作物制作：2018年11月下旬～12月上旬<br>
調査・運用：2018年12月5日、6日<br>
### B.論文
骨組みの立案：2018年11月中旬<br>
論文執筆<br>
（文献パート）：2018年11月下旬～<br>
（調査パート）：2018年12月上旬～<br>
## What
### A.制作物
・PHPにて色名を表示させ、名前を記入してもらうアンケートフォームを作成した。その回答はMySQLでデータベース化した。<br>
・そのデータベースから指定した設問の回答だけを呼び出して閲覧できるようにするwebサイトを作成した。
### B.論文
・色を視覚し、「ある色名に当てはまる」と認識するメカニズムについて論じた。<br>
・日本語における色の命名の歴史をまとめた。<br>
・色命名の歴史の延長線上にあるものとしての調査結果をまとめた。<br>
## Why
・色彩の認識、というものに興味があった。<br>
・現代の私たちにとって色名は「既に定められたもの」である。しかしそれを改めて名づけるとなった場合どのように名づけを行うのか、ひいては色彩をどのように捉えているのかを知りたいと考えたから。<br>
## How：A.制作
### 1.構想
5月くらい：<br>
「色彩の持つアウラ」（「色彩の持つエモみ」）というものに興味があり、写真から色彩を抽出して自分で名づけられるアプリを構想<br>
→Adobe Captureを使用して試したところ、いまひとつピンとこずに頓挫<br>
10月末：残り期間と相談し、カラーコードを入力したり色を選択したりすると伝統色名を表示するwebサイトを作成しようと考える<br>
→先生に相談したところ、「制作物で何をしたいのかが明確でない」「色を名づけるという初期のゴールに立ち返るべき」とのFBを受け、軌道修正<br>
→先生のアドバイスを受け、色名を名づけるwebサイトの制作をしようと固める<br>
### 2.制作
■11月頭：PHPの学習開始<br>
『詳細! PHP 7+MySQL 入門ノート』を紙で購入。読みながらサンプルコードをいじる、という形式で学習。<br>
前半はひとしきり何を行えるのかを習得し、後半は自分の制作物に必要そうな部分のみ試す、という形で学習。<br>
これは、と思うところがあれば、サンプルコードを書き換えて自分の制作物っぽいものを作り、モチベーションを保っていた。<br>
計1週間～10日くらいで学習を終える。<br>
なお、何ができるのかは学習できたが、知識はついていない感覚。本当であればもう少し時間を取って、自力でコーディングすることをお勧めする。<br>
<br>
■11月中旬～下旬：アンケートフォームのコーディング<br>
先述のテキストのサンプルコードファイルをコピーし、内容を書き換えたりコードを付け加えたりという形で作成した。<br>
7割くらい自力でできたものの、PHPとMySQLの連動ができない（原因：コードの不備）、コードを実行しようとしたらエラーが出る（原因：おそらくMAMPを起動していなかった）などで先生に相談しに行った。<br>
何より期限までに完成させることを重視し、詰まった！と思ったらすぐに先生にアポを取るようにしていた。<br>
その結果、技術面のサポートだけでなく、デザイン面のアドバイス（bootlegの使用・スマートフォン対応画面の作成）もいただいた。<br>
ひいては結果閲覧画面の作成という新たなミッションも頂いた。<br>
<br>
■11月下旬：結果閲覧画面のコーディング<br>
こちらは本来行う予定ではなかったが、先生のアドバイスを受け急遽作成することにした。<br>
HTMLで検索画面を表示させ、リンクを押すときに定義づけを行って、MySQLから必要な結果だけを呼び出すという構造で作成した。<br>
サンプルコードに該当するものがなかったため、自力でコーディングしようと試みるが、指定した結果だけを表示させることができず、先生に相談。<br>
その結果、ほぼ先生に作っていただくような形になってしまった。<br>
普通にプログラミングを学習していれば、そうはならなかったのではないか、ということが反省点。<br>

### 3.調査実行
①LINEにて、ゼミLINEのメンバー全員、計38名に個別でアンケートフォームのURLを送付した。加えてインスタのストーリーに調査の概要を掲載し、声をかけてくれた3名にも調査を依頼した。指定した回答期限内（2日間）に投稿された回答は30件、うちゼミ生は27件であった。<br>
②回答が完了したと知らせてくれた相手に対して、結果閲覧画面のURLを送付し、見た感想を送ってくれるように頼んだ。帰ってきた感想は15件であった。<br>
<br>
11月の下旬にはアンケートフォームが完成していたが、論文パートとの兼ね合いで調査の実行を遅らせていた。<br>
今考えると、調査を優先して進めていれば集計が楽だったし、余裕を持って集計方法を考えることができたのではないかと思う。<br>

## How：B.論文執筆
制作のテーマに対して、論文で何を論じてよいかわからなかったため、とりあえず図書館で本を借りて、論文のトピックを定めることからはじめた。<br>
書きたいと思ったトピックを順不同にリストアップし、流れに沿うように並び替えるという形で論文の骨組みを作成した。<br>
しかし書きたい・論じたいことが絞れていなかったため、論文が無駄に長くなってしまった。何を書くためにどの情報が必要なのかという取捨選択が必要。<br>
また戸山図書館に絞って資料を調べていたら、中央図書館にいい（網羅性の高い）資料があることに提出直前まで気づかなかった。文キャン民は気を付けるべし。<br>

# プログラミングで苦労した点
## 色名閲覧画面トップ
PHPを用いて、ラジオボタンで選択をして検索を掛ける形式を考えていたが、先生に相談したところ、HTMLで書き、リンクから結果表示ページに飛ばすという形式をすすめられた。<br>
![2019-01-24](https://user-images.githubusercontent.com/43635302/51662366-f25b5b00-1ff6-11e9-8311-8efdea81217c.png)<br>
以下が該当ページのコードである。<br>
```<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">

<title>色名をさがす</title>
// BootstrapのCSS読み込み 
<link href="css/bootstrap.css" rel="stylesheet">
// jQuery読み込み 
<script type="text/javascript" src="js/jquery-3.3.1.min.js"></script>
// BootstrapのJS読み込み
<script src="js/bootstrap.min.js"></script>
　</head>

<body>
<div><ul>
<div class="pt-3 pl-3">色から色名をさがす</div><br>
<div class="px-4"><h5>みたい色名を選んでください。</h5><br></div>

// ここから色名を表示させるコード
<div class="pt-3 pl-3">
<div style="width:200px; height:100px; background:#0067C0;">
</div></div>
<div class="pt-1 pl-3"><label>色A：</label><br></div>
　<div class="pl-5">
　　<li><a href="sikimeimiru.php?param=iroa">  呼ばれている色名</a></li>
　</label>
　<label>
　　<li><a href="sikimeimiru.php?param=nadukea">  つけられた色名</a>
　</label>
</div><br>

// ここまでで1セット。以下5色ぶん繰り返し 
<div class="pt-3 pl-3">
<div style="width:200px; height:100px; background:#007D7F;">
</div></div>
<div class="pt-1 pl-3"><label>色B：</label><br></div>
　<div class="pl-5">
　　<li><a href="sikimeimiru.php?param=irob">  呼ばれている色名</a></li>
　</label>
　<label>
　　<li><a href="sikimeimiru.php?param=nadukeb">  つけられた色名</a>
　</label>
</div><br>

<div class="pt-3 pl-3">
<div style="width:200px; height:100px; background:#FFBE00;">
</div></div>
<div class="pt-1 pl-3"><label>色C：</label><br></div>
　<div class="pl-5">
　　<li><a href="sikimeimiru.php?param=iroc">  呼ばれている色名</a></li>
　</label>
　<label>
　　<li><a href="sikimeimiru.php?param=nadukec">  つけられた色名</a>
　</label>
</div><br>

<div class="pt-3 pl-3">
<div style="width:200px; height:100px; background:#BE0032;">
</div></div>
<div class="pt-1 pl-3"><label>色D：</label><br></div>
　<div class="pl-5">
　　<li><a href="sikimeimiru.php?param=irod">  呼ばれている色名</a></li>
　</label>
　<label>
　　<li><a href="sikimeimiru.php?param=naduked">  つけられた色名</a>
　</label>
</div>
</div><br>

<div class="pt-3 pl-3">
<div style="width:200px; height:100px; background:#838383;">
</div></div>
<div class="pt-1 pl-3"><label>色E：</label><br></div>
  <div class="pl-5">
　  <li><a href="sikimeimiru.php?param=iroe">  呼ばれている色名</a></li>
  </label>
  <label>
　  <li><a href="sikimeimiru.php?param=nadukee">  つけられた色名</a>
  </label>
  </div>
  </label><br>
// 本当はここまででよかった。以下は苦闘の名残として残ってしまったが使えない検索ボタン 
    <div class="pt-3 pl-3">
<input type="submit"　button type="button" class="btn btn-default btn-lg" value=" 検索 "></ul>
  </form>
</div>
</body>
</html>
```
## 色名閲覧画面
上記検索ページ同様、必要な色名だけを表示させる方法を先生に教えて頂いた。言い訳をすると、参考書を詰め込んだだけではだめだった。表示はこのような感じになる。<br>
![2019-01-24 2](https://user-images.githubusercontent.com/43635302/51662816-5fbbbb80-1ff8-11e9-988c-4a4cfcbb7fdb.png)<br>
以下に該当ページのコードを掲載する。<br>
```
<?php
require_once("lib/util.php");
// データベースユーザ
$user = 'testuser';
$password = 'creativemediard';
// 利用するデータベース
$dbName = 'color';
// MySQLサーバ
$host = 'localhost:8889';
// MySQLのDSN文字列
$dsn = "mysql:host={$host};dbname={$dbName};charset=utf8";
?>

<!DOCTYPE html>
<html lang="ja">
  <head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1">
<title>色名をみる</title>
<!-- BootstrapのCSS読み込み -->
<link href="css/bootstrap.css" rel="stylesheet">
<!-- jQuery読み込み -->
<script type="text/javascript" src="js/jquery-3.3.1.min.js"></script>
<!-- BootstrapのJS読み込み -->
<script src="js/bootstrap.min.js"></script>
<!-- Main Stylesheet File - workhtmlより。-->
<!-- テーブル用のスタイルシート -->
</head>
<body>
<div>

  <?php

  $param = $_GET['param'];

  //MySQLデータベースに接続する
  try {
    $pdo = new PDO($dsn, $user, $password);
    // プリペアドステートメントのエミュレーションを無効にする
    $pdo->setAttribute(PDO::ATTR_EMULATE_PREPARES, false);
    // 例外がスローされる設定にする
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
    echo "データベース{$dbName}に接続しました。", "<br><br>";
    // SQL文を作る（プレースホルダを使った式）
    $sql = "SELECT age, gender,{$param} FROM colorname";
    // プリペアドステートメントを作る
    $stm = $pdo->prepare($sql);
    // プレースホルダに値をバインドする
    // SQL文を実行する
    $stm->execute();
    // 結果の取得（連想配列で受け取る）
    $result = $stm->fetchAll(PDO::FETCH_ASSOC);

    $columnName = "";

    if ($param == "iroa") {
      $columnName = "こう呼ぶ";
    } else if ($param == "irob") {
      $columnName = "こう呼ぶ";
    } else if ($param == "iroc") {
      $columnName = "こう呼ぶ";
    }else if ($param == "irod") {
      $columnName = "こう呼ぶ";
    }else if ($param == "iroe") {
      $columnName = "こう呼ぶ";
    }else if ($param == "nadukea") {
      $columnName = "つけられた名前";
    }else if ($param == "nadukeb") {
      $columnName = "つけられた名前";
    }else if ($param == "nadukec") {
      $columnName = "つけられた名前";
    }else if ($param == "nadukeb") {
      $columnName = "つけられた名前";
    }else if ($param == "nadukee") {
      $columnName = "つけられた名前";
}
  ?>


<?php
    if ($param == "iroa" || $param == "nadukea") {
      echo "<ul><div style=\"height:100px; background:#0067C0;\"></div></div>";
    }
    else if ($param == "irob" || $param == "nadukeb") {
      echo "<ul><div style=\"height:100px; background:#007D7F;\"><br></div></div>";
    }
    else if ($param == "iroc" || $param == "nadukec") {
      echo "<ul><div style=\"height:100px; background:#FFBE00;\"></div></div>";
    }
    else if ($param == "irod" || $param == "naduked") {
      echo "<ul><div style=\"height:100px; background:#BE0032;\"></div></div>";
    }
    else if ($param == "iroe" || $param == "nadukee") {
      echo "<ul><div style=\"height:100px; background:#838383;\"></div></div>";
    }
    echo "<table class = table >";
    echo "<thead><tr>";
    echo "<th>", "性別", "</th>";
    echo "<th>", "年齢", "</th>";
    echo "<th>", $columnName , "</th>";
    echo "</tr></thead>";
    // 値を取り出して行に表示する
    echo "<tbody>";
    foreach ($result as $row){
      // １行ずつテーブルに入れる
      echo "<tr>";
      echo "<td>", es($row['gender']), "</td>";
      echo "<td>", es($row['age']), "</td>";
      echo "<td>", es($row[$param]), "</td>";
      echo "</tr>";
    }
    echo "</tbody>";
    echo "</table>";

  } catch (Exception $e) {
    echo '<span class="error">エラーがありました。</span><br>';
    echo $e->getMessage();
    exit();
  }

  ?>
  <div class="pt-3 pl-3">
<input type="button" button type="button" class="btn btn-default btn-lg" value="戻る" onclick="location.href='sikimeiserch.html'">
<br>
<div class="pt-3 pl-3">
</div></div>
</body>
</html>
```

# 反省
## 【工夫した点】
・回答がスマホ・PCどちらでもできるようにした。<br>
・フォームの質問文を参考文献を参考にして作成した。質問文に誤解を与えず、適切な答えをもらえるようにした。
## 【できなかったこと】
・調査対象に選んだ色が、暗めの色に偏っていた。<br>
　JIS慣用色名を基準に「赤」「青」「黄」を選んだが、そのどれもが一般的な/私が想像していた「赤」「青」「黄」よりも暗く見えた。そのため、「一般的な色を見てもらって」それを何色と呼ぶか、という調査だったはずが、その暗さを表現する回答が多く、想定していたような回答を得ることができなかった。<br>
## 【なぜできなかったのか】
・JIS慣用色名に拘ってしまった。既存の色名に依存せず、自由に色を名づけるという研究の趣旨が、JIS慣用色名に頼ることによって揺らいでいるのではないか、と今思えば考えてしまう。<br>
・自分で色を選択できるほどの自信がなく、先行研究に倣ってJIS慣用色名を使用してしまった。
・JIS慣用色名に指定されているCMYKと、コーディングに用いるRGBとの間でぶれが発生することを認識していなかった。<br>
・また、偏りが出ていることに気づいた時点で、再調査を行う時間があればよかったが、時間がなくそのまま考察につなげるしかなかった。<br>
<br>
・そもそも時間がなさすぎて、論文内容の取捨選択・適切な考察など、様々なことがうやむやなまま提出してしまった。字数は36,000字で、前半だけ読むと文学部の論文みたいになっている。しかし焦点がぼけてしまったり、何の話をしているのかわからなくなってしまったり。見切り発車で書き始めてしまったので不要な部分が多い。<br>
## 【今後の展望】
・RGB値などに基づいて、より明るい色の調査を行う。<br>
・結果閲覧画面にコメント機能・スタンプ機能を設け、回答者同士が交流できるようにする。<br>
・論文の前半で論じた日本語における色の名づけと、回答内容を照らし合わせ、傾向を見る。<br>