* [CALL命令（Call Procedure）](https://web.archive.org/web/20180123224723/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/CALL.html)

またJMP系の命令。めんどくせー。

```
0xE8 cw | CALL rel16
0xE8 cd | CALL rel32
```

ジャンプ先の表現が`cw`と`cd`なので、WORD/DWORDサイズで格納しないといけない。これがたぶんJMPと違う。