* ここの部分をwineでオリジナルのnaskを使って実行してみる
```
		JMP		entry
```

* バイナリをダンプして腑分けしてみる

```
          ここ

          0011 2233 4455 6677 8899 aabb ccdd eeff 
-------------------------------------------------------------------
00000000: eb4e 9048 454c 4c4f 4950 4c00 0201 0100  .N.HELLOIPL.....
00000010: 02e0 0040 0bf0 0900 1200 0200 0000 0000  ...@............
00000020: 400b 0000 0000 29ff ffff ff48 454c 4c4f  @.....)....HELLO
00000030: 2d4f 5320 2020 4641 5431 3220 2020 0000  -OS   FAT12   ..
00000040: 0000 0000 0000 0000 0000 0000 0000 0000  ................
00000050: b800 008e d0bc 007c 8ed8 8ec0 be74 7c8a  .......|.....t|.
```

* `eb`から`b8`までのオフセット値は`0x4e: 78` ?
* `offset = destination - source   + sizeof(opcode)`
* `4e     = 0x50 - 0x00 - 2`

| Index         | What          |
| ------------- |:-------------:|
| 0x00          | eb            |
| 0x01          | 4e            |
| 0x50          | b8            |


* [JMP命令（Jump）](http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/JMP.html)
```
0xEB cb	JMP rel8	次の命令との相対オフセットだけ相対ショートジャンプする
0xE9 cw	JMP rel16	次の命令との相対オフセットだけ相対ニアジャンプする
0xE9 cd	JMP rel32	次の命令との相対オフセットだけ相対ニアジャンプする
```

* 実装メモ

```
     // label: (label_dstと呼ぶ)
     // 1) label_dstの位置を記録する → label_dst_stack
     // 2) 同名のlabel_srcが保存されていれば、オフセット値を計算して終了

     // OPECODE label (label_srcと呼ぶ)
     // 1) 同名のlabel_dstが保存されていれば、オフセット値を計算して終了
     // 2) 同名のlabel_dstが保存されていなければ、label_srcの位置を保存する → label_src_stack
```

* `harib00f` でも同じような問題
  * `offset = destination - source   + sizeof(opcode)`
  * `4e     = 0x50 - 0x00 - 2`


  * 始点(source): `ORG 0x7c00`
  * 終点(destination): `JMP 0xc200`
  * `offset: 0x4555` = `dst: 0xc200` - `src: 0x7c00` - `0xAB`