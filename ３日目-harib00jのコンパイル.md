# 全体の構成

- naskfunc.nas

```
; naskfunc
; TAB=4

[FORMAT "WCOFF"]                ; オブジェクトファイルを作るモード  
[BITS 32]                       ; 32ビットモード用の機械語を作らせる


; オブジェクトファイルのための情報

[FILE "naskfunc.nas"]           ; ソースファイル名情報

        GLOBAL  _io_hlt         ; このプログラムに含まれる関数名


; 以下は実際の関数

[SECTION .text]     ; オブジェクトファイルではこれを書いてからプログラムを書く

_io_hlt:    ; void io_hlt(void);
        HLT
        RET
```

アセンブラ自体は簡単そうに見えるが、出力する側からすると面倒なことこの上ない。テキストがどのように出力されるか頭出しをすると…

<a href="http://f.hatena.ne.jp/panzer-jagdironscrap1/20161120175714"><img src="http://img.f.hatena.ne.jp/images/fotolife/p/panzer-jagdironscrap1/20161120/20161120175714.png" alt="20161120175714"></a>

| nask                  | 出力されるバイナリ   |
| --------------------- | ------------------ |
|`[FORMAT "WCOFF"]`     | 画像のNTヘッダの部分 |
|`[BITS 32]`            | あんまり意味なし     |
|`[FILE "naskfunc.nas"]`| セクションヘッダ     |

