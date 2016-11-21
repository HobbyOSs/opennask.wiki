* リンク後のファイル内容比較

[harib00iの比較](http://mergely.com/R63EmhpK/)

### 右が正規なosaskツールで出力したバイナリ

* １箇所目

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

要はこのへん

```
        DD      2880            ; 400b0000
        DB      0,0,0x29        ; 000029
        DD      0xffffffff      ; ffffffff
        DB      "HARIBOTEOS "   ; 48415249424f54454f5320
        DB      "FAT12   "      ; 4641543132202020
        RESB    18              ; 000000000000000000000000000000000000
```

* ２箇所目

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202435"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202435.png" alt="20161121202435"></a>

```
0000760 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa		0000760 00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
0001000 f0 ff ff 03 40 00 ff 0f 00 00 00 00 00 00 00 00	      |	0001000 f0 ff ff ff 0f 00 00 00 00 00 00 00 00 00 00 00
0001020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00		0001020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
*								*
0012000 f0 ff ff 03 40 00 ff 0f 00 00 00 00 00 00 00 00	      |	0012000 f0 ff ff ff 0f 00 00 00 00 00 00 00 00 00 00 00
0012020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00		0012020 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
*								*
0023000 4f 53 20 20 20 20 20 20 53 59 53 20 18 00 4e b5	      |	0023000 48 41 52 49 42 4f 54 45 53 59 53 20 00 00 00 00
0023020 74 49 74 49 00 00 4e b5 74 49 02 00 80 04 00 00	      |	0023020 00 00 00 00 00 00 55 63 67 49 02 00 64 01 00 00
0023040 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00		0023040 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

* ３箇所目

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202436"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202436.png" alt="20161121202436"></a>