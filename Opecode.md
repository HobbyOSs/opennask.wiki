* ここの部分をwineでオリジナルのnaskを使って実行してみる

```
entry:
		MOV		AX,0			; レジスタ初期化
		MOV		SS,AX
		MOV		SP,0x7c00
		MOV		DS,AX
		MOV		ES,AX
		MOV		SI,msg
```

* バイナリをダンプして腑分けしてみる

[X86 Opcode and Instruction Reference Home](http://ref.x86asm.net/coder32.html)

↑お役立ちツール

```
// 初っ端からやってくれる、なんらかの省略記法だろうか？
// MOV AX,0
// [0 = 00000000]
00b8

// MOV SS,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
8e00

// MOV SP,0x7c00
// B8+r ??? 7c00はわかるんだが
bcd0 7c00

// MOV DS,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
// [d8 = 11011000]
d88e
// MOV ES,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
// [c0 = 11000000]
c08e

// ここから先は別の部分にジャンプする
// MOV SI,msg
74be 8a7c
```

* AXになにも詰めずにダンプしてみた結果

* ModR/Mバイトの解釈のしかた
[xx,xxx,xxx] -> mod,reg&opecode,r/m

```
; MOV SS,AX
; [d0 = 11/010/000]
d08e
; MOV CS,AX
; [c8 = 11/001/000]
c88e
; MOV DS,AX
; [d8 = 11/011/000]
d88e
; MOV ES,AX
; [c0 = 11/000/000]
c08e
```
