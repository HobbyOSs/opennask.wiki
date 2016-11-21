* リンク後のファイル内容比較

### 右が正規なosaskツールで出力したバイナリ

## １箇所目 FAT12の仕様

* [対象のdiff](http://mergely.com/R63EmhpK/)
* [[feature/adjust osask style] Fix binary format as same as osask](https://github.com/Hiroyuki-Nagata/opennask/pull/14) で修正

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202434"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202434.png" alt="20161121202434"></a>

[３日目のアセンブラをダンプ（前編）- harib00a](https://github.com/Hiroyuki-Nagata/opennask/wiki/%EF%BC%93%E6%97%A5%E7%9B%AE%E3%81%AE%E3%82%A2%E3%82%BB%E3%83%B3%E3%83%96%E3%83%A9%E3%82%92%E3%83%80%E3%83%B3%E3%83%97%EF%BC%88%E5%89%8D%E7%B7%A8%EF%BC%89#harib00a) に詳細を書きました。

* ボリューム ラベル `HARIBOTEOS` の部分
  * `mformat -l HARIBOTEOS`

* ボリューム シリアル番号 `0xffffffff` の部分
  * `mformat -N 0xffffffff`

* 全セクター数(Large Sector) `0x400b0000` の部分
  * `-t Specifies the number of tracks on the disk. `
  * `-T Specifies the number of total sectors on the disk. Only one of these 2 options may be specified (tracks or total sectors) `
  * `mformat -T 2880 -t 160`
  * このコマンドを打っても、全セクター数(Large Sector)には値は入らない。「FAT12/16ボリュームで総セクタ数が0x10000未満のとき、このフィールドは無効値(0)でなければならなず、真の値はBPB_TotSec16に設定される。」から。

```
全セクター数              : 2880
トラックあたりのセクター数  : 18
トラック数                : 2880/18 = 160
```

```
00000020: 400b 0000 0000 29ff ffff ff48 4152 4942  @.....)....HARIB
00000030: 4f54 454f 5320 4641 5431 3220 2020 0000  OTEOS FAT12   ..
```

## ２箇所目 リンカが付加するファイル名の違い

* [対象のdiff](http://mergely.com/A41tvCXh/)

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202435"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202435.png" alt="20161121202435"></a>

`FAT12` の仕様らしい。指し示す場所がずれてる？

[Gaku's Space Wiki - FAT ( File Allocation Table )](http://gaku.s12.xrea.com/wiki/main.cgi?c=g&p=OS%2FFile+System%2FFAT)

* 1byte目は FAT ID で F0 とか F8 とか、続く 2byte は FF である。
  * 他を直したら直りそうなのでスルー

```
0001000 | f0 ff ff ff 0f 00 00 00 00 00 00 00 00 00 00 00
0012000 | f0 ff ff ff 0f 00 00 00 00 00 00 00 00 00 00 00
```

２箇所目の後半、`0x00002600` バイト以降を見ると明らかに違いがある
OS自作入門 p.372によれば、どうやらこれは構造体らしい。p.701ページにそれの中身が書いてあるので書き写す。

```
struct FILEINFO {
    unsigned char name[8], ext[3], type;
    char reserve[10];
    unsigned short time, date, clustno;
    unsinged int size;
}
```

![NASK環境からの解脱 - より](https://cloud.githubusercontent.com/assets/1238507/19854819/6a7e9162-9fb4-11e6-9796-1d4b485a7253.jpg)

`0x2600` 以降は結合したファイルの名前とかが入ってそうだ。正確な仕様は未調査。

* `haribote.img(正規版)`  

```
00002600: 4841 5249 424f 5445 5359 5320 0000 0000  HARIBOTESYS ....
00002610: 0000 0000 0000 5563 6749 0200 6401 0000  ......UcgI..d...
00002620: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00002630: 0000 0000 0000 0000 0000 0000 0000 0000  ................
```

* `haribote.img(不正規版)`  
  * ここも、`mformat -l HARIBOTESYS` で指定すれば修正できるが、修正しなくても問題ないように見える

```
00002600: 4841 5249 424f 5445 4f53 2008 0000 f1ba  HARIBOTEOS .....
00002610: 7549 7549 0000 f1ba 7549 0000 0000 0000  uIuI....uI......
00002620: 4f53 2020 2020 2020 5359 5320 1800 f1ba  OS      SYS ....
00002630: 7549 7549 0000 f1ba 7549 0200 8004 0000  uIuI....uI......
```

## ３箇所目

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202436"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202436.png" alt="20161121202436"></a>