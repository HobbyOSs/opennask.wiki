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
```
// 初っ端からやってくれる、なんらかの省略記法だろうか？
// MOV AX,0
00b8

// MOV SS,AX
// 8E /r | MOV Sreg,r/m16** | Move r/m16 to segment register
8e00

// MOV SP,0x7c00
// B8+r ??? 7c00はわかるんだが
bcd0 7c00

// 
d88e c08e 74be 8a7c
```