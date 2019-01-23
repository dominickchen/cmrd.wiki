## はじめに
## 作品紹介
心臓電話
自身の鼓動を遠方の相手に伝えることのできるデバイス。
普段意識することのない拍動を、日常的なコミュニケーションとして捉え直し、生活の一部として取り入れるのが目的。
<br>
<a href="https://gyazo.com/0db1853b90a3682f5ed5eed7386d176a"><img src="https://i.gyazo.com/0db1853b90a3682f5ed5eed7386d176a.png" alt="Image from Gyazo" width="300"/></a>
## 研究の流れ
### 1.リサーチ
* [心臓ピクニック](http://www.junji.org/heartbeatpicnic/indexj.htm)<br>
* [振動電話 ふるえ](http://touch100.org/book/201510/contents1.html)<br>
電話という離れた空間で振動を送り合うという新しいコミュニケーションのあり方。
* [体温ハート(2010)](https://www.youtube.com/watch?v=hFLuzy2UkfM)<br>
* [Pillow-talk(2015)](http://www.littleriot.com/pillow-talk/)<br>
使うユーザー(who)と使われる時間(where)の使うときを想定して設計されている。
* [MomenzzGLOBE(2017)](http://www.junji.org/heartbeatpicnic/indexj.htm)

### ２.アンケート集計
・実態調査（聞き取り形式）
実施期間：2018年8月1日〜8月10日の10日間
実施方法：電話
・アンケート調査
実施期間：2018年10月1日〜10月15日の二週間
実施方法：Googleフォームによるアンケート
拡散方法：LINE
集計人数：190人

### ３.プロトタイプ作成

鼓動をバイブレーションで表現することを実践。

```
#include <Wire.h>
#include "Adafruit_DRV2605.h"

Adafruit_DRV2605 drv;

#define LED 4//indicator, Grove - LED is connected with D4 of Arduino
boolean led_state = LOW;//state of LED, each time an external interrupt 
                //will change the state of LED
unsigned char counter;
unsigned long temp[21];
unsigned long sub;
bool data_effect=true;
unsigned int heart_rate = 60;//the measurement result of heart rate

const int max_heartpluse_duty = 2000;//you can change it follow your system's request.
            //2000 meams 2 seconds. System return error 
            //if the duty overtrip 2 second.
void setup()
{
  //pinMode(LED, OUTPUT);
  pinMode(4, OUTPUT);
  Serial.begin(9600);
  Serial.println("Please ready your chest belt.");
  delay(5000);
  arrayInit();
  Serial.println("Heart rate test begin.");
  attachInterrupt(0, interrupt, RISING);//set interrupt 0,digital port 2

 // Setup for haptics motor driver
  drv.begin();
  drv.setWaveform(1, 0);
}
void loop()
{
//digitalWrite(LED, led_state);//Update the state of the indicator

  drv.go();
  delay(1000*60/heart_rate); 
  Serial.println("鼓動がしました。");
}
/*Function: calculate the heart rate*/
void sum()
{
 if(data_effect)
    {
      heart_rate=1200000/(temp[20]-temp[0]);//60*20*1000/20_total_time 
      //Serial.print("Heart_rate_is:\t");
      Serial.println(heart_rate);
    }
   data_effect=1;//sign bit
}
/*Function: Interrupt service routine.Get the sigal from the external interrupt*/
void interrupt()
{
    temp[counter]=millis();
  //Serial.println(counter,DEC);
  //Serial.println(temp[counter]);
    switch(counter)
  {
    case 0:
      sub=temp[counter]-temp[20];
      //Serial.println(sub);
      break;
    default:
      sub=temp[counter]-temp[counter-1];
      //Serial.println(sub);
      break;
  }
    if(sub>max_heartpluse_duty)//set 2 seconds as max heart pluse duty
  {
    data_effect=0;//sign bit
    counter=0;
    //Serial.println("Heart rate measure error,test will restart!" );
    arrayInit();
  }
    if (counter==20&&data_effect)
    {
    counter=0;
    sum();
    }
    else if(counter!=20&&data_effect)
    counter++;
    else 
    {
    counter=0;
    data_effect=1;
    }
    
}
/*Function: Initialization for the array(temp)*/
void arrayInit()
{
  for(unsigned char i=0;i < 20;i ++)
  {
    temp[i]=0;
  }
  temp[20]=millis();
}



```

### ４.研究

### ５.設計

```
```

### ６.実験
setup

how
実験は計3回のタームに分けて行った。<br>
・ターム1：通常通りの通話を3分間行う<br>
・ターム2：実際に心臓電話を触った上での通話を3分間通話を行う<br>
・ターム3：部屋を入れ替えた上で心臓電話を触ってもらい、3分間通話を行う。<br>
※部屋を入れ替える理由として、一方的にしか伝わらない心臓電話を両者に体験してもらうためである。<br>
※1回のタームが終了するごとに、Room Bにある心拍センサ付属のマイコンボードを電源であるPCから外し、3秒時間をおいて接続しなおす。<br>

### ７.執筆・まとめ

## 【今後の改善点】
* 遠距離恋愛の男女を対象としている以上、今後も対象者に焦点を当てた実験を行っていくべき。
* 隣接した部屋の距離から本来の目的である「遠隔通信」を目指してシステムを改良する必要がある。
* 伝える側へのデバイスの形状や伝えている感覚も意識して設計していくべき。

## 【今後の展望】
遠距離恋愛以外のシチュエーションに応用
（ex : 感情と言葉の一致しない悩みを抱える人、幼少期思春期の助け、遠くにいる家族や介護の場面など家族とのコミュニケーションを手助けするという意味でも展開ができそう)