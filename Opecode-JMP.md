* ここの部分をwineでオリジナルのnaskを使って実行してみる
```
		JMP		entry
```

* バイナリをダンプして腑分けしてみる

```
eb4e
```

* [JMP命令（Jump）](http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/JMP.html)
```
0xEB cb	JMP rel8	次の命令との相対オフセットだけ相対ショートジャンプする
0xE9 cw	JMP rel16	次の命令との相対オフセットだけ相対ニアジャンプする
0xE9 cd	JMP rel32	次の命令との相対オフセットだけ相対ニアジャンプする
```