* [CALL命令（Call Procedure）](https://web.archive.org/web/20180123224723/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/CALL.html)

```
0xE8 cw | CALL rel16
0xE8 cd | CALL rel32
```

ジャンプ先の表現が`cw`と`cd`なので、WORD/DWORDサイズで格納しないといけない。これがたぶんJMPと違う。

[[How does the CPU distinguish 'CALL rel16' (E8 cw) and 'CALL rel32' (E8 cd)?](https://stackoverflow.com/questions/44882315/how-does-the-cpu-distinguish-call-rel16-e8-cw-and-call-rel32-e8-cd)](https://stackoverflow.com/a/44882433/2565527)