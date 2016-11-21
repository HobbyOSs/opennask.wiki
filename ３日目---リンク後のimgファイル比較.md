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

## ３箇所目 gccが出力するオブジェクトファイルの違い

最後はわりと明確で、単純にgccが出力するオブジェクトファイルがデカすぎる。余計なものが入りまくっているので動かないだけのようだ。

* `haribote.img(正規版)`  
    * さっきのメモリマップの通り、`0x4200`からきれいにバイナリが入っている

```
# ここからはasmhead.nasの内容
00004200: b013 b400 cd10 c606 f20f 08c7 06f4 0f40  ...............@
00004210: 01c7 06f6 0fc8 0066 c706 f80f 0000 0a00  .......f........
00004220: b402 cd16 a2f1 0fb0 ffe6 2190 e6a1 fae8  ..........!.....
00004230: b500 b0d1 e664 e8ae 00b0 dfe6 60e8 a700  .....d......`...
00004240: 0f01 162a c30f 20c0 6625 ffff ff7f 6683  ...*.. .f%....f.
00004250: c801 0f22 c0eb 00b8 0800 8ed8 8ec0 8ee0  ..."............
00004260: 8ee8 8ed0 66be 30c3 0000 66bf 0000 2800  ....f.0...f...(.
00004270: 66b9 0000 0200 e875 0066 be00 7c00 0066  f......u.f..|..f
00004280: bf00 0010 0066 b980 0000 00e8 6000 66be  .....f......`.f.
00004290: 0082 0000 66bf 0002 1000 66b9 0000 0000  ....f.....f.....
000042a0: 8a0e f00f 6669 c900 1200 0066 81e9 8000  ....fi.....f....
000042b0: 0000 e839 0066 bb00 0028 0067 668b 4b10  ...9.f...(.gf.K.
000042c0: 6683 c103 66c1 e902 7410 6766 8b73 1466  f...f...t.gf.s.f
000042d0: 01de 6766 8b7b 0ce8 1400 6766 8b63 0c66  ..gf.{....gf.c.f
000042e0: ea1b 0000 0010 00e4 6424 0275 fac3 6766  ........d$.u..gf
000042f0: 8b06 6683 c604 6766 8907 6683 c704 6683  ..f...gf..f...f.
00004300: e901 75ea c300 0000 0000 0000 0000 0000  ..u.............
00004310: 0000 0000 0000 0000 ffff 0000 0092 cf00  ................
00004320: ffff 0000 289a 4700 0000 1700 10c3 0000  ....(.G.........

# ここからはbootpack.c
00004330: 0000 3100 4861 7269 0000 0000 0000 3100  ..1.Hari......1.
00004340: 0000 0000 3400 0000 0000 00e9 0900 0000  ....4...........
00004350: 0000 3100 5589 e5eb fe55 89e5 5de9 f2ff  ..1.U....U..]...
00004360: ffff 0000 0000 0000 0000 0000 0000 0000  ................
```

* `haribote.img(不正規版)`  

```
```

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202436"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202436.png" alt="20161121202436"></a>