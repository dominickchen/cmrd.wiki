# 目次
* 5W1H
* 反省


# 5W1H
## Who
企画・制作・執筆：杉町 愛美（4年/1期生）


## Where
制作：自室<br/>
実験：自室、飲食店等どこでも<br/>
発表：ゼミ教室


## When
企画：2018年6月頃～<br/>
プログラミング学習：2018年9月頃～<br/>
制作：2018年11月下旬頃～<br/>
実験：2018年12月6日～12日<br/>
論文執筆：2018年12月初旬頃～<br/>
発表：2018年12月20日



## What
間食を我慢した際の行動を記録する加算型のダイエットアプリ


## Why
* 食事記録アプリは行動を「許容摂取カロリーがあとどれだけ残っているか」という減算型で確認するものが多いため 
* 食事記録アプリは食べたものに関してしか記録できず、食べるのを我慢したものには触れることがないから
* 食事は毎度記録しなければならないが、間食であれば記録頻度も少なく手軽であるから
* どれだけ我慢できたかという行為を積み上げ、それを可視化することでやる気につながると考えたから


## How
### 6月頃：企画段階
就活もひと段落し、卒業制作にとりかかり始めた時期。<br/>
この時は子ども向けの自由な調理体験ができるゲームを作ろうと考えていた。<br/>


と、同時に制作が終わったら数多のアプリを使用しても中々長続きしなかった自分に最適なダイエットアプリを作ろうと構想。<br/>
その際参考にしていたのが[「ぜい肉で育つダイペット」](https://itunes.apple.com/jp/app/%E3%81%9C%E3%81%84%E8%82%89%E3%81%A7%E8%82%B2%E3%81%A4%E3%83%80%E3%82%A4%E3%83%9A%E3%83%83%E3%83%88/id588284013?mt=8)と[「ダイエット・カロリー・体重記録アプリもぐたん」](https://play.google.com/store/apps/details?id=com.web.halo.memo&hl=ja)。<br/>
ダイペットは減らした贅肉が餌になりペットが大きくなる、というところから何かしらの努力が加算されていくシステム、もぐたんは食べ物のアイコンから食事したものを選ぶだけ、というところからアイコン型の簡易的な食事管理アプリであるところを構想した。



### 9月下旬頃：プログラミング学習
この時点でもまだ調理体験アプリの方を作る目的で動いていた。<br/>
当初iPhoneを所持していたため、iOSでの制作を考えていたが、肝心のMacを持っていないことや、先生のMacを貸与してもらいそれを独占して制作を行うことが難しいと判断したため、対応端末をiPhoneからAndroid端末に変更、加えて言語もswiftからjavaに変更。<br/>
怒涛のjava習得期間が始まる。<br/>

学習に使用したのは[Progate](https://prog-8.com/)のjavaコース。<br/>
ただし、あまり実践向きではなく、本当に0から基礎を学ぶ程度の学習にオススメである。<br/>

### 11月下旬頃：制作開始
当初から考えていた調理体験アプリの方が難航。<br/>
写真を撮影し、画像化した後ユーザーのタッチイベントにたいしてリアルタイムに処理をかけて形を変化させるというコードが初心者には到底無理だったためテーマ変更。<br/>

6月頃ぼんやり作ろうと思っていたダイエットアプリの製作に着手。<br/>
機能としては<br/>
・間食を「がまん」した際に我慢したカロリーを記録、総がまんカロリーに加算し記録<br/>
・「がまん」したカロリーを代わりに画面内のキャラクター「しぼうちゃん」が摂取、成長<br/>
・「がまん」したカロリーを摂取していた場合、どの程度現体重から体重が増えていたかを試算<br/>
というものをメイン機能とした。<br/>

制作する際に使用したソフトはAndroid Studio<br/>
言語はjavaに代わりKotlinを主に使用した。<br/>
Kotlinで制作するにあたって参考にした書籍は[『はじめてのAndroidプログラミング 第3版』](https://www.amazon.co.jp/dp/4797395818/ref=asc_df_47973958182569155/?tag=jpgo-22&creative=9303&creativeASIN=4797395818&linkCode=df0&hvadid=295678107984&hvpos=2o1&hvnetw=g&hvrand=5308335902635083804&hvpone=&hvptwo=&hvqmt=&hvdev=c&hvdvcmdl=&hvlocint=&hvlocphy=1009308&hvtargid=pla-525150538771&th=1&psc=1)<br/>
章ごとに簡単なアプリを制作するので実践的に基礎が学べてオススメである。<br/>

以下実際に制作に用いたコード

・メイン画面のレイアウト

```xml:activity_main.xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.constraint.ConstraintLayout
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto"
        xmlns:tools="http://schemas.android.com/tools"
        android:id="@+id/constraintLayout"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        tools:context=".MainActivity">

    <ImageView
            android:layout_width="900dp"
            android:layout_height="644dp" app:srcCompat="@drawable/back"
            app:layout_constraintTop_toTopOf="parent" app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintBottom_toBottomOf="parent" app:layout_constraintEnd_toEndOf="parent"
            android:id="@+id/backImage" android:layout_marginTop="8dp"
            app:layout_constraintVertical_bias="0.751" app:layout_constraintHorizontal_bias="0.1"
            android:scaleType="fitCenter"/>
    <Button
            android:layout_width="383dp"
            android:layout_height="83dp" app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintBottom_toBottomOf="parent" app:layout_constraintEnd_toEndOf="parent"
            android:id="@+id/gaman" android:text="@string/gaman"
            style="@style/Widget.AppCompat.Button.Colored" app:layout_constraintHorizontal_bias="0.51"
            android:textStyle="bold" android:textAllCaps="true" android:textSize="30sp"/>
    <ImageView
            app:srcCompat="@drawable/shibou"
            app:layout_constraintTop_toTopOf="parent" app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintBottom_toBottomOf="parent" app:layout_constraintEnd_toEndOf="parent"
            android:id="@+id/shibou" app:layout_constraintVertical_bias="0.65"
            android:layout_width="200px" android:layout_height="200px"/>



    <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            app:layout_constraintTop_toTopOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            android:layout_marginTop="16dp"
            android:layout_marginStart="4dp"
            android:id="@+id/calorie"
            android:textStyle="bold"
            android:textSize="18sp"
            android:typeface="normal"
            android:background="@drawable/flame_style"
            android:paddingBottom="8dp"
            android:paddingLeft="8dp"
            android:paddingRight="8dp"
            android:paddingTop="8dp" tools:text='"総がまんカロリー\n %1d kcal"'/>
    <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/weight"
            android:textStyle="bold" android:textSize="18sp" android:typeface="normal"
            android:layout_marginTop="16dp"
            app:layout_constraintTop_toTopOf="parent" android:layout_marginEnd="8dp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toEndOf="@+id/calorie" android:layout_marginStart="8dp"
            android:background="@drawable/flame_style" android:paddingBottom="8dp"
            android:paddingLeft="8dp"
            android:paddingRight="8dp"
            android:paddingTop="8dp" app:layout_constraintHorizontal_bias="1.0" tools:text='"しぼうちゃんの体重\n %1d kg"'/>
    <Button
            android:text="リセット"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:id="@+id/reset" android:layout_marginTop="8dp"
            app:layout_constraintTop_toBottomOf="@+id/calorie" app:layout_constraintStart_toStartOf="parent"
            android:layout_marginStart="8dp"/>

</android.support.constraint.ConstraintLayout>
```

これでこのような画面ができる<br/>
![メイン画面画像](https://i.gyazo.com/9ecf92ceaf836523ac23e13c667aae9f.png)

補足として「しぼうちゃんの体重」などの周りを囲み角丸はコードで別にカスタマイズしており、上記コードだと@drawable/flame_styleにあたる。参考までにそのコードも記載する。

```xml:flame_style.xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
       android:shape="rectangle">

    <!-- 背景色 -->
    <solid android:color="#ffffff" />

    <!-- 角の丸み -->
    <corners android:radius="6dp" />

    <!-- 枠線 width:線の幅、color:線の色 -->
    <stroke
            android:width="2dp"
            android:color="#753524" />

</shape>
```



# 反省
## 【工夫した点】
*  
*  

##  【できなかったこと】
*  
*   

## 【なぜできなかったのか】
*  
* 

## 【今後の展望】
*  
*