* [SUB命令（Subtract）](http://softwaretechnique.jp/OS_Development/Tips/IA32_Instructions/SUB.html)

It's a bit troublesome

```
0x2C ib		SUB AL, imm8		ALからimm8を引きます
0x2D iw		SUB AX, imm16		AXからimm16を引きます
0x2D id		SUB EAX, imm32		EAXからimm32を引きます
0x80 /5 ib	SUB r/m8, imm8		r/m8からimm8を引きます
0x81 /5 iw	SUB r/m16, imm16	r/m16からimm16を引きます
0x81 /5 id	SUB r/m32, imm32	r/m32からimm32を引きます
0x83 /5 ib	SUB r/m16, imm8		r/m16から符号拡張したimm8を引きます
0x83 /5 ib	SUB r/m32, imm8		r/m32から符号拡張したimm8を引きます
0x28 /r		SUB r/m8, r8		r/m8からr8を引きます
0x29 /r		SUB r/m16, r16		r/m16からr16を引きます
0x29 /r		SUB r/m32, r32		r/m32からr32を引きます
0x2A /r		SUB r8, r/m8		r8からr/m8を引きます
0x2B /r		SUB r16, r/m16		r16からr/m16を引きます
0x2B /r		SUB r32, r/m32		r32からr/m32を引きます

```