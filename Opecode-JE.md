* [Jcc命令（Jump If Condition Is Met）](https://web.archive.org/web/20141230031050/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/Jcc.html)

if文的な要素らしい。ニーモニックは多いのでリンク先を参照。

* 例
```
        JE      fin       ; 7409      ; 0x74 0xCB | JE rel8      | 等しい場合ショートジャンプします
```


```
0x74 0xCB        JE rel8       (ZF=1で)等しい場合ショートジャンプする
0x0F 0x84 cw/cd  JE rel16/32   (ZF=1で)等しい場合ニアジャンプします 
```