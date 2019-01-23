## 1ページ目
### html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>金額確認</title>
    <link rel="stylesheet" href="stylesheet1.css">
  </head>
<body>
<div class="header">
  <h1>金額を確認してください</h1>
</div>
<div class="main">
  <h2>1500 円</h2>
  <input type="button" value="進む" onclick="location.href='2member.php'">
</form>
</div>
</body>
</html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}
.main h2{
  font-size:60px;
  text-align:center;
}

input{
  display:block;
  margin-top:170px;
  margin-left: auto;
  margin-right:auto;
  font-size:30px;

}
`
## 2ページ目
### html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>店員選択</title>
    <link rel="stylesheet" href="stylesheet2.css">
</head>
<body>
  <div class="header">
    <h1>チップを渡す店員を選択してください</h1>
  </div>
  <div>
    <?php
    require_once("util.php");
    // 文字エンコードの検証
    if (!cken($_POST)){
      $encoding = mb_internal_encoding();
      $err = "Encoding Error! The expected encoding is " . $encoding ;
      // エラーメッセージを出して、以下のコードをすべてキャンセルする
      exit($err);
    }
    // HTMLエスケープ（XSS対策）
    $_POST = es($_POST);
    ?>

    <?php
    // エラーを入れる配列
    $error = [];
    // POSTされた「性別」を取り出す
    if (isSet($_POST["member"])){
      // 性別かどうか確認する
      $memberValues = ["青木","伊藤","加藤","菊池","小林","佐藤","鈴木","高橋","田中","中村","藤原","松本","山田","吉田","渡辺","贈らない"];
      $isMember = in_array($_POST["member"], $memberValues);
      // $sexValuesに含まれている値ならばOK
      if ($isMember){
        // 性別ならば処理とフォーム表示の値で使う
        $member = $_POST["member"];
      } else {
        $member = "error";
        $error[] = "「店員」に入力エラーがありました。";
      }
    } else {
      // POSTされた値がないとき
      $isMember = false;
      $member = "青木";
    }

    ?>

    <?php
    // 初期値で選択するかどうか
    function selected($value, $question){
      if (is_array($question)){
        // 配列のとき、値が含まれていればtrue
        $isSelected = in_array($value, $question);
      } else {
        // 配列ではないとき、値が一致すればtrue
        $isSelected = ($value===$question);
      }
      if ($isSelected) {
        // 選択する
        echo "selected";
      } else {
        echo "";
      }
    }
   ?>

    <div class="main">
      <div class="sentaku">
       <label>店員
          <select name="member">
              <option value="青木" <?php selected("青木", $member); ?> >青木</option>
              <option value="伊藤" <?php selected("伊藤", $member); ?> >伊藤</option>
              <option value="加藤" <?php selected("加藤", $member); ?> >加藤</option>
              <option value="菊池" <?php selected("菊池", $member); ?> >菊池</option>
              <option value="小林" <?php selected("小林", $member); ?> >小林</option>
              <option value="佐藤" <?php selected("佐藤", $member); ?> >佐藤</option>
              <option value="鈴木" <?php selected("鈴木", $member); ?> >鈴木</option>
              <option value="高橋" <?php selected("高橋", $member); ?> >高橋</option>
              <option value="田中" <?php selected("田中", $member); ?> >田中</option>
　　　　　　　 <option value="中村" <?php selected("中村", $member); ?> >中村</option>
              <option value="藤原" <?php selected("藤原", $member); ?> >藤原</option>
              <option value="松本" <?php selected("松本", $member); ?> >松本</option>
              <option value="山田" <?php selected("山田", $member); ?> >山田</option>
              <option value="吉田" <?php selected("吉田", $member); ?> >吉田</option>
              <option value="渡辺" <?php selected("渡辺", $member); ?> >渡辺</option>
              <option value="贈らない" <?php selected("贈らない", $member); ?> >贈らない</option>
          </select>
      </label>
     </div>
     <div class="btn">
        <input class="susumu" type="button" value="進む"  onclick="location.href='3chip.php'">
        <input class="modoru" type="button" value="戻る"  onclick="location.href='1money.php'">
     </form>
   </div>
  </div>
  </body>
  </html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}

label{
  display:inline-block;
}

select{
  display:inline-block;
  font-size:50px;
}

.sentaku{
  text-align: center;
  font-size:50px;
  font-weight:bolder;
  margin-top: 40px;
}

.susumu{
  display:block;
  margin-top:141px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}

.modoru{
  display:block;
  margin-top:50px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}
`
##3ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>チップ入力</title>
    <link rel="stylesheet" href="stylesheet3.css">
  </head>
<body>
<div class="header">
  <h1>チップを入力してください</h1>
</div>
<div class="main">
  　<div class="nyuryoku">
     <form method="POST" action="4comment.php" >
     <label>チップ
     <input class="chip" type="number" name="chip" > 円
     </label>
     <p><span>贈らない場合は0をいれてください</span></p>
   </div>
  　<input class="susumu" type="submit" value="進む">
     </form>
　  <input class="modoru" type="button" value="戻る" onclick="location.href='2member.php'">
  </div>
</div>
</body>
</html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}

.chip{
  display:inline-block;
  font-size: 50px;
  width:200px;"
}

label{
  display:inline-block;
  font-size:50px;
}

.nyuryoku{
  text-align: center;
  font-size:50px;
  font-weight:bolder;
  margin-top: 20px;
}
.nyuryoku p span{
  display:block;
  margin-top:-45px;
  font-size:28px;
  font-weight: lighter;
  color:#666666;
}

.susumu{
  display:block;
  margin-top:18px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}

.modoru{
  display:block;
  margin-top:26px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}
`

##4ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>コメント入力</title>
    <link rel="stylesheet" href="stylesheet4.css">
  </head>
<body>
<div class="header">
  <h1>コメントを入力してください</h1>
</div>
<div class="main">
  <textarea placeholder="任意で入力をお願いします"></textarea>
  <form method="POST" action="5total.php">
    <input type="hidden" name="chip" value="<?=$_POST["chip"]?>">
　  <input class="susumu" type="submit" value="進む" >
　  <input class="modoru" type="button" value="戻る" onclick="location.href='3chip.php'">
  </form>
</div>
</body>
</html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}

textarea{
  display:block;
  width:800px;
  height:150px;
  margin-top: 50px;
  margin-left: auto;
  margin-right: auto;
  font-size:20px;
}

.susumu{
  display:block;
  margin-top:28px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}

.modoru{
  display:block;
  margin-top:26px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}
`

##5ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>合計金額確認</title>
    <link rel="stylesheet" href="stylesheet5.css">
  </head>
<body>
<div class="header">
  <h1>合計金額を確認してください</h1>
</div>
<div class="main">
  <h2>1500 円 ＋　<?php
   $chip = $_POST['chip'];
   echo $chip; ?> 円 = <?php
    $total = 1500 + $chip;
    echo $total; ?> 円</h2>
  <div class="btn">
  <form method="POST" action="6genkin.php">
    <input type="hidden" name="chip" value="<?=$_POST["chip"]?>">
 　 <input class="genkin" type="submit" value="現金で払う">
  </form>
  <form method="POST" action="7card.php">
    <input type="hidden" name="chip" value="<?=$_POST["chip"]?>">
 　 <input class="card" type="submit" value="カードで払う">
  </form>
 　 <input class="genkin" type="button" value="戻る" onclick="location.href='4comment.php'">
  </div>
</div>
</body>
</html>`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}
.main h2{
  font-size:60px;
  text-align:center;
}

.genkin{
  display:block;
  margin-top:10px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}

.card{
  display:block;
  margin-top:10px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}

.modoru{
  display:block;
  margin-top:0px;
  margin-left:auto;
  margin-right:auto;
  font-size:30px;
}
`

##6ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>現金決済</title>
    <link rel="stylesheet" href="stylesheet6.css">
  </head>
<body>
<div class="header">
  <h1>現金をいれてください</h1>
</div>
<div class="main">
  <h2><?php
   $chip = $_POST['chip'];
   $total = 1500 + $chip;
   echo $total;?> 円</h2>
   <input type="button" value="完了" onclick="location.href='8finish.php'">
</div>
</body>
</html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}
.main h2{
  font-size:60px;
  text-align:center;
}

input{
  display:block;
  margin-top:170px;
  margin-left: auto;
  margin-right:auto;
  font-size:30px;

}`

##7ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>カード決済</title>
    <link rel="stylesheet" href="stylesheet7.css">
  </head>
<body>
<div class="header">
  <h1>カードを挿入してください</h1>
</div>
<div class="main">
  <h2><?php
   $chip = $_POST['chip'];
   $total = 1500 + $chip;
   echo $total;?> 円</h2>
   <input type="button" value="完了" onclick="location.href='8finish.php'">
</div>
</body>
</html>`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}
.main h2{
  font-size:60px;
  text-align:center;
}

input{
  display:block;
  margin-top:170px;
  margin-left: auto;
  margin-right:auto;
  font-size:30px;

}
`

##8ページ目
###html
`<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="utf-8">
    <title>完了画面</title>
    <link rel="stylesheet" href="stylesheet8.css">
  </head>
<body>
<div class="header">
  <h1>決済が完了しました</h1>
</div>
<div class ="main">
  <h2>ありがとうございました</h2>
  <h2>またお越しください</h2>
  <input type="button" value="終了" onclick="location.href='1money.php'">
</div>
</body>
</html>
`
###CSS
`body {
  font-family: "Avenir Next";
}

.header{
  background-color:#8A0808;
  height:50px;
  width:100%;
  text-align: center;
  color:#FFFFFF;
}
.main h2{
  font-size:60px;
  text-align:center;
}

input{
  display:block;
  margin-top:100px;
  margin-left: auto;
  margin-right:auto;
  font-size:30px;

}
`