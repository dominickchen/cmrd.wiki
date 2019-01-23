# 目次
・5W1H<br/>
・反省
# 5W1H
## Who
上野安貴子(うえのあきこ) ドミニクゼミ1期生
## Where
## When
論文執筆：2018年11月中旬～12月上旬<br/>
制作：2018年10月中旬～12月上旬
## What
実世界の植物と連動して遊べる植物育成ゲーム
## Why
VRやARなど、リアルとバーチャルの境界を曖昧なものにするゲームが増えているが、結局のところプレイヤーはVRゴーグルやスマートフォンの画面を見ているに過ぎない。<br/>
その点で、文字通り「画面を越えた」といえるようなゲームを作ってみたいと思ったから。
## How
### 7月中旬：制作物の仮仕様決定
・以前から「空間を生かすことでリアルとバーチャルを連携させるのはどうか」というフィードバックをゼミ中に受けていた。<br/>
・それを踏まえ、プレイヤーの生活空間のインテリアと連動したゲーム＝ゲーム内の植物（以下、CG植物）に触る（クリックして撫でる）とCG植物は嬉しそうに左右に揺れ、現実世界の植物（以下、インテリア植物）も同じように揺れることで、実際に癒しを得ながら遊べるゲームを作ろうと考えた。<br/>
・CG化が楽そうなシンプルなデザインの[フェイクグリーン](https://www.nitori-net.jp/store/ja/ec/InteriorLifeGoods/FakegreenGreen/8241522s?ptr=item)をニトリにて購入。<br/>
[![Image from Gyazo](https://i.gyazo.com/afcf5d4f9aeea97d552a9d8646c3986a.jpg)](https://gyazo.com/afcf5d4f9aeea97d552a9d8646c3986a)
### 10月中旬：CGモデリング 
・購入したフェイクグリーンをフリーの3DCGソフトBlenderにてモデリングした。<br/>
[![Image from Gyazo](https://i.gyazo.com/0d77c70d0f39439aa00a09ad60989fd4.jpg)](https://gyazo.com/0d77c70d0f39439aa00a09ad60989fd4)<br/>
参考：[Blender Tutorial For Beginners: Coffee Cup - 1 of 2](https://www.youtube.com/watch?v=y__uzGKmxt8)
### 10月中旬：ゲーム制作（前半）
・作成したCG植物のモデルをフリーのゲーム制作ソフトUnityにインポートした。<br/>
[![Image from Gyazo](https://i.gyazo.com/f12102b7bce2a4c39eca8f7ba7eac994.jpg)](https://gyazo.com/f12102b7bce2a4c39eca8f7ba7eac994)<br/>
・開いた右手のイラストを描き、カーソルに設定した。<br/>
・「左クリックをすると、1秒間CG植物が左右に揺れる」という処理をC#で記述。


```
using UnityEngine;
using System.Collections;

public class SwingScript : MonoBehaviour
{
	public float speed = 1.0f;　// 揺れる速さ
	public float maxRotation = 10.0f;　// 揺れる最大角度
	public float swingDuration = 3f;　// 揺れる秒数

	void Update()
	{
		if (Input.GetMouseButtonDown(0))　// 左クリックすると
		{
			StartCoroutine(Swing(swingDuration));　// コルーチン開始
		}
	}

	private IEnumerator Swing(float duration)
	{
		float startTime = Time.time;
		float endTime = startTime + duration;
		while (Time.time < endTime)
		{
			float timeSinceStart = Time.time - startTime;
			transform.rotation = Quaternion.Euler(0.0f, 0.0f, maxRotation * Mathf.Sin(timeSinceStart * speed));
			yield return null;
		}
	}
}
```


参考：[Unity Answers](https://answers.unity.com/index.html)
### 11月上旬～12月上旬：ゲーム制作（後半）、電子工作
・「左クリックをすると、1秒間インテリア植物が左右に揺れる」という出力のやり方が分からなかったため、先生にアドバイスを貰った。<br/>
・同時に「もっとゲーム要素を加えないとゲームとはいえない」というフィードバックもいただいたため、「3日間ゲームを起動しないと画面が暗転し、操作できなくなってしまう（植物の死）」というゲームオーバーを追加した。


```
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;

public class GameOver: MonoBehaviour {

		float startTime;
		float limitTime= 259200.0f;　// 3日間

		void Start()
		{
			startTime = Time.time;
		}

		void Update()
		{
			if (Time.time - startTime > limitTime)　// 3日間操作しないと
			{	
				SceneManager.LoadScene("GameOverScene");　// ゲームオーバーシーンに遷移
			}
		}
	}
```


参考：[Unity Answers](https://answers.unity.com/index.html)/[Unityでゲームの停止時間を取得する](http://smartgames.hatenablog.com/entry/2016/04/12/231948)/[Unity3D:一定時間マウス操作が無いと動き出す](http://narudesign.com/devlog/unity-auto-rotate/)/[Unityでフェードイン／フェードアウトを実装する方法](https://tama-lab.net/2017/07/unity%E3%81%A7%E3%83%95%E3%82%A7%E3%83%BC%E3%83%89%E3%82%A4%E3%83%B3%EF%BC%8F%E3%83%95%E3%82%A7%E3%83%BC%E3%83%89%E3%82%A2%E3%82%A6%E3%83%88%E3%82%92%E5%AE%9F%E8%A3%85%E3%81%99%E3%82%8B%E6%96%B9/)<br/>
<br/>
・アドバイスを踏まえ、Arduino unoと[マイクロサーボ9g SG－90](http://akizukidenshi.com/catalog/g/gM-08761/)を購入。<br/>
・UnityとArduinoを連携させるアセットUNIDUINOを買うも、バージョンに対応していなかったため、[UDUINO](https://assetstore.unity.com/packages/tools/input-management/uduino-arduino-and-unity-communication-simple-fast-and-stable-78402)という別のアセットを購入。手順に従い連携させた。<br/>
参考：[Unity2017でUDUINOを使ってArduino接続](https://qiita.com/mizuki_izuna/items/236f11e557a339634630)<br/>
・インテリア植物を分解し、茎とマイクロサーボを合体させ、それを切り抜いた土部分に埋め込んだ。<br/>
[![Image from Gyazo](https://i.gyazo.com/c113e976dbc300de8057a9954c678aec.jpg)](https://gyazo.com/c113e976dbc300de8057a9954c678aec)<br/>
・「左クリックをすると、1秒間インテリア植物が左右に揺れる＝マイクロサーボが左右に回転する」という処理をC#で記述し完成。


```
using UnityEngine;
using System.Collections;
using Uduino;

public class ControllServo : MonoBehaviour {

	[Range(0,255)]
	public int servoValue;

	void Start () 
	{
		UduinoManager.Instance.pinMode (9, PinMode.Servo);   
	}
		
	void Update () 
		{
		if (Input.GetMouseButtonDown (0))　// 左クリックすると
		{　
			UduinoManager.Instance.analogWrite (9, 0);　// サーボが0まで回転

			Invoke ("DelayMethod", 0.5f);　// 0.5秒後に
		}
	}

	void DelayMethod () 
	{
		UduinoManager.Instance.analogWrite (9, 30);　// サーボが30まで回転
	}
}
```


参考：[Control a Servo from Unity - Easy Uduino Tutorial](https://www.youtube.com/watch?v=wDI3Wjdt4UM)<br/>
[![Image from Gyazo](https://i.gyazo.com/50b946c36d1455d40a3593b9ceee7508.jpg)](https://gyazo.com/50b946c36d1455d40a3593b9ceee7508)
### 12月上旬：実験
・5名には5分間、2名には5日間、計7名に本ゲームで遊んでもらった。
# 反省
## 【工夫した点】
・CG植物とインテリア植物の揺れる動きを似せることができた。
## 【できなかったこと】
・インテリア植物を正確にモデリングすることができなかった。<br/>
・ゲーム要素（ランダム性やコレクション要素など）をあまり加えることができなかった。
## 【なぜできなかったのか】
・技術的な問題。
## 【今後の展望】
・よりゲーム要素を加えることで、育成ゲームとして多くの人に遊んでもらいたい。<br/>
・リアル（マウス入力）→デジタル（CG植物の揺れ）→リアル（インテリア植物の揺れ）という入力/出力のかたちを生かせば、「画面を越えた」といえるゲームは作れるのではないだろうか。
## 【卒論】
[URL](https://drive.google.com/open?id=1pXlL3KbgJAOUvAkZ6C0tGMqaZfU20CMz)