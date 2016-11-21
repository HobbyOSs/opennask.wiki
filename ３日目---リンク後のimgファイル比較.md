* リンク後のファイル内容比較

[harib00iの比較](http://mergely.com/R63EmhpK/)

### 右が正規なosaskツールで出力したバイナリ

* １箇所目

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161121202434"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161121/20161121202434.png" alt="20161121202434"></a>

* `HARIBOTEOS FAT12` の部分が消えてしまっている
  * コマンドに HARIBOTEOS を指定して解消 
  * `mformat -f 1440 -l HARIBOTEOS -C -B ${03_day_harib00i_IPLB} -i ${03_day_harib00i_OS}`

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