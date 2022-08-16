* [INT命令（Call to Interrupt Procedure）](https://web.archive.org/web/20201011135454/http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/INT.html)

簡単そうな命令だ

```
0xCC	INC 3	割り込み3（デバッガへのトラップ）
0xCD ib	INC imm8	割り込みベクタ番号のバイトサイズの即値による指定
0xCE	INCO	割り込み4（OFが1である場合）
```

* 例
```
	INT	0x10	; cd10 ; 
```