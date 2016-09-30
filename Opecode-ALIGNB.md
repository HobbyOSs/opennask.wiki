* ALIGNB

  * [tools/nask - hrb-wiki](http://hrb.osask.jp/wiki/?tools/nask)
```
ALIGNB ? は、 ALIGN ?, RESB 1 の省略形
```

* [ALIGN](https://stackoverflow.com/questions/11277652/what-is-the-meaning-of-align-an-the-start-of-a-section/11277804#11277804)

```
ALIGN疑似命令には数値Xが続く。このXは２の倍数でなければならない。例えば、2,4,8,16など。
この疑似命令は後に続く命令や即値の並びを強制することができる、そのメモリーアドレスはXの倍数となる。
前にある命令/データとALIGN疑似命令の間の空間はNULL命令（もしくはそれと互換のものMOV, EAX, EAXなど）で埋められる。
NULLはデータのアラインメントの区切りの中に入る。
XはALIGN疑似命令が参照されるデフォルトのアラインメント空間以上には大きくできない。
それはデフォルトのアラインメント空間以下の大きさでなければならない
```

* [4.11.12 ALIGN and ALIGNB: Data Alignment](http://www.nasm.us/doc/nasmdoc4.html#section-4.11.12)